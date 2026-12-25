name: Fabriquer l'APK
on:
  push:
  workflow_dispatch:
permissions:
  contents: write
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'
      - name: Ecrire le projet
        run: |
          mkdir -p src/main/java/com/monrepertoire
          cat > settings.gradle <<'EOF'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          rootProject.name = 'repertoire'
          EOF
          cat > build.gradle <<'EOF'
          plugins { id 'com.android.application' version '8.7.3' }
          android {
              namespace 'com.monrepertoire'
              compileSdk 35
              defaultConfig {
                  applicationId 'com.monrepertoire'
                  minSdk 24
                  targetSdk 34
                  versionCode 1
                  versionName '1.0'
              }
          }
          EOF
          cat > src/main/AndroidManifest.xml <<'EOF'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
            <uses-permission android:name="android.permission.READ_MEDIA_AUDIO"/>
            <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" android:maxSdkVersion="32"/>
            <application android:label="Mon répertoire" android:theme="@android:style/Theme.Material.NoActionBar">
              <activity android:name=".MainActivity" android:exported="true"
                  android:configChanges="orientation|screenSize|keyboardHidden|uiMode">
                <intent-filter>
                  <action android:name="android.intent.action.MAIN"/>
                  <category android:name="android.intent.category.LAUNCHER"/>
                </intent-filter>
              </activity>
            </application>
          </manifest>
          EOF
          cat > src/main/java/com/monrepertoire/MainActivity.java <<'EOF'
          package com.monrepertoire;

          import android.Manifest;
          import android.app.Activity;
          import android.content.ContentUris;
          import android.content.pm.PackageManager;
          import android.database.Cursor;
          import android.media.MediaPlayer;
          import android.net.Uri;
          import android.os.Build;
          import android.os.Bundle;
          import android.provider.MediaStore;
          import android.text.Editable;
          import android.text.TextWatcher;
          import android.widget.*;
          import java.util.ArrayList;

          public class MainActivity extends Activity {
              static class Song {
                  long id; String name;
                  Song(long i, String n) { id = i; name = n; }
                  public String toString() { return name; }
              }
              ArrayList<Song> all = new ArrayList<>(), shown = new ArrayList<>();
              ArrayAdapter<Song> adapter;
              MediaPlayer player;
              int current = -1, errors = 0;
              TextView title;
              Button play;
              EditText search;

              String permission() {
                  return Build.VERSION.SDK_INT >= 33 ? Manifest.permission.READ_MEDIA_AUDIO
                          : Manifest.permission.READ_EXTERNAL_STORAGE;
              }

              protected void onCreate(Bundle b) {
                  super.onCreate(b);
                  LinearLayout root = new LinearLayout(this);
                  root.setOrientation(LinearLayout.VERTICAL);
                  root.setPadding(24, 24, 24, 24);
                  search = new EditText(this);
                  search.setHint("Chercher un titre");
                  search.setSingleLine();
                  ListView list = new ListView(this);
                  adapter = new ArrayAdapter<>(this, android.R.layout.simple_list_item_1, shown);
                  list.setAdapter(adapter);
                  title = new TextView(this);
                  title.setTextSize(18);
                  title.setPadding(0, 16, 0, 16);
                  LinearLayout bar = new LinearLayout(this);
                  Button prev = button(bar, "⏮");
                  play = button(bar, "▶");
                  Button next = button(bar, "⏭");
                  root.addView(search);
                  root.addView(list, new LinearLayout.LayoutParams(-1, 0, 1));
                  root.addView(title);
                  root.addView(bar);
                  setContentView(root);

                  list.setOnItemClickListener((p, v, i, id) -> start(all.indexOf(shown.get(i))));
                  prev.setOnClickListener(v -> step(-1));
                  next.setOnClickListener(v -> step(1));
                  play.setOnClickListener(v -> {
                      if (player == null) step(1);
                      else if (player.isPlaying()) { player.pause(); play.setText("▶"); }
                      else { player.start(); play.setText("⏸"); }
                  });
                  search.addTextChangedListener(new TextWatcher() {
                      public void beforeTextChanged(CharSequence s, int a, int c, int d) {}
                      public void onTextChanged(CharSequence s, int a, int c, int d) { filter(); }
                      public void afterTextChanged(Editable e) {}
                  });

                  if (checkSelfPermission(permission()) == PackageManager.PERMISSION_GRANTED) load();
                  else requestPermissions(new String[]{permission()}, 1);
              }

              Button button(LinearLayout bar, String text) {
                  Button b = new Button(this);
                  b.setText(text);
                  b.setTextSize(22);
                  bar.addView(b, new LinearLayout.LayoutParams(0, -2, 1));
                  return b;
              }

              public void onRequestPermissionsResult(int code, String[] p, int[] r) {
                  if (r.length > 0 && r[0] == PackageManager.PERMISSION_GRANTED) load();
                  else title.setText("Autorise l'accès à la musique dans les réglages, puis rouvre l'application.");
              }

              void load() {
                  String[] cols = {MediaStore.Audio.Media._ID, MediaStore.Audio.Media.TITLE};
                  try (Cursor c = getContentResolver().query(MediaStore.Audio.Media.EXTERNAL_CONTENT_URI,
                          cols, MediaStore.Audio.Media.IS_MUSIC + " != 0", null,
                          MediaStore.Audio.Media.TITLE + " COLLATE NOCASE")) {
                      while (c != null && c.moveToNext()) all.add(new Song(c.getLong(0), c.getString(1)));
                  }
                  title.setText(all.isEmpty() ? "Aucune musique trouvée sur ce téléphone" : all.size() + " morceau(x)");
                  filter();
              }

              void filter() {
                  String q = search.getText().toString().toLowerCase();
                  shown.clear();
                  for (Song s : all) if (s.name.toLowerCase().contains(q)) shown.add(s);
                  adapter.notifyDataSetChanged();
              }

              void step(int d) {
                  if (all.isEmpty()) return;
                  start(current < 0 ? 0 : (current + d + all.size()) % all.size());
              }

              void start(int i) {
                  current = i;
                  if (player != null) player.release();
                  player = new MediaPlayer();
                  Uri uri = ContentUris.withAppendedId(MediaStore.Audio.Media.EXTERNAL_CONTENT_URI, all.get(i).id);
                  try {
                      player.setDataSource(this, uri);
                      player.setOnPreparedListener(p -> { errors = 0; p.start(); play.setText("⏸"); });
                      player.setOnCompletionListener(p -> step(1));
                      player.setOnErrorListener((p, a, c) -> { if (++errors < 3) step(1); return true; });
                      player.prepareAsync();
                      title.setText(all.get(i).name);
                  } catch (Exception e) {
                      title.setText("Impossible de lire ce fichier");
                  }
              }

              protected void onDestroy() {
                  super.onDestroy();
                  if (player != null) player.release();
              }
          }
          EOF
      - name: Compiler
        run: gradle assembleDebug
      - name: Publier l'APK
        env:
          GH_TOKEN: ${{ github.token }}
        run: gh release create "v${{ github.run_number }}" build/outputs/apk/debug/repertoire-debug.apk --title "Version ${{ github.run_number }}" --notes "APK Android"
