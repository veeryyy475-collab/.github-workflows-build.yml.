name: Build APK

on:
  push:
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Create project files
        run: |
          mkdir -p app/src/main/java/com/example/textkb app/src/main/res/xml

          cat > settings.gradle <<'EOF'
          pluginManagement {
              repositories {
                  google()
                  mavenCentral()
                  gradlePluginPortal()
              }
          }
          dependencyResolutionManagement {
              repositories {
                  google()
                  mavenCentral()
              }
          }
          rootProject.name = "TextKB"
          include ':app'
          EOF

          cat > build.gradle <<'EOF'
          plugins {
              id 'com.android.application' version '8.5.2' apply false
          }
          EOF

          cat > gradle.properties <<'EOF'
          org.gradle.jvmargs=-Xmx2g -Dfile.encoding=UTF-8
          android.useAndroidX=false
          EOF

          cat > app/build.gradle <<'EOF'
          plugins {
              id 'com.android.application'
          }

          android {
              namespace 'com.example.textkb'
              compileSdk 34

              defaultConfig {
                  applicationId 'com.example.textkb'
                  minSdk 24
                  targetSdk 34
                  versionCode 1
                  versionName '1.0'
              }

              compileOptions {
                  encoding 'UTF-8'
                  sourceCompatibility JavaVersion.VERSION_17
                  targetCompatibility JavaVersion.VERSION_17
              }
          }
          EOF

          cat > app/src/main/AndroidManifest.xml <<'EOF'
          <?xml version="1.0" encoding="utf-8"?>
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <application
                  android:label="Text Keyboard"
                  android:allowBackup="true">

                  <activity
                      android:name=".MainActivity"
                      android:exported="true">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>

                  <service
                      android:name=".KbService"
                      android:label="Text Keyboard"
                      android:permission="android.permission.BIND_INPUT_METHOD"
                      android:exported="true">
                      <intent-filter>
                          <action android:name="android.view.InputMethod" />
                      </intent-filter>
                      <meta-data
                          android:name="android.view.im"
                          android:resource="@xml/method" />
                  </service>
              </application>
          </manifest>
          EOF

          cat > app/src/main/res/xml/method.xml <<'EOF'
          <?xml version="1.0" encoding="utf-8"?>
          <input-method xmlns:android="http://schemas.android.com/apk/res/android"
              android:settingsActivity="com.example.textkb.MainActivity" />
          EOF

          cat > app/src/main/java/com/example/textkb/MainActivity.java <<'EOF'
          package com.example.textkb;

          import android.app.Activity;
          import android.content.Intent;
          import android.content.SharedPreferences;
          import android.os.Bundle;
          import android.provider.Settings;
          import android.text.InputType;
          import android.view.inputmethod.InputMethodManager;
          import android.widget.Button;
          import android.widget.EditText;
          import android.widget.LinearLayout;
          import android.widget.ScrollView;
          import android.widget.TextView;
          import android.widget.Toast;

          public class MainActivity extends Activity {
              static final int COUNT = 50;
              final EditText[] fields = new EditText[COUNT];

              @Override
              protected void onCreate(Bundle savedInstanceState) {
                  super.onCreate(savedInstanceState);
                  SharedPreferences sp = getSharedPreferences("kb", MODE_PRIVATE);
                  int pad = (int) (16 * getResources().getDisplayMetrics().density);

                  ScrollView sv = new ScrollView(this);
                  LinearLayout root = new LinearLayout(this);
                  root.setOrientation(LinearLayout.VERTICAL);
                  root.setPadding(pad, pad, pad, pad);
                  sv.addView(root);

                  TextView info = new TextView(this);
                  info.setText("Text Keyboard\n\n1) Включи клавиатуру\n2) Выбери её в любом чате\n3) Впиши тексты ниже и нажми «Сохранить»\n");
                  info.setTextSize(16);
                  root.addView(info);

                  Button enable = new Button(this);
                  enable.setText("1. Включить клавиатуру");
                  enable.setOnClickListener(v -> startActivity(new Intent(Settings.ACTION_INPUT_METHOD_SETTINGS)));
                  root.addView(enable);

                  Button pick = new Button(this);
                  pick.setText("2. Выбрать клавиатуру");
                  pick.setOnClickListener(v -> ((InputMethodManager) getSystemService(INPUT_METHOD_SERVICE)).showInputMethodPicker());
                  root.addView(pick);

                  Button save1 = new Button(this);
                  save1.setText("Сохранить");
                  save1.setOnClickListener(v -> {
                      save();
                      Toast.makeText(this, "Сохранено", Toast.LENGTH_SHORT).show();
                  });
                  root.addView(save1);

                  for (int i = 0; i < COUNT; i++) {
                      EditText e = new EditText(this);
                      e.setHint("Текст " + (i + 1));
                      e.setText(sp.getString("t" + i, ""));
                      e.setInputType(InputType.TYPE_CLASS_TEXT | InputType.TYPE_TEXT_FLAG_MULTI_LINE);
                      fields[i] = e;
                      root.addView(e);
                  }

                  Button save2 = new Button(this);
                  save2.setText("Сохранить");
                  save2.setOnClickListener(v -> {
                      save();
                      Toast.makeText(this, "Сохранено", Toast.LENGTH_SHORT).show();
                  });
                  root.addView(save2);

                  setContentView(sv);
              }

              void save() {
                  SharedPreferences.Editor ed = getSharedPreferences("kb", MODE_PRIVATE).edit();
                  for (int i = 0; i < COUNT; i++) {
                      ed.putString("t" + i, fields[i].getText().toString());
                  }
                  ed.apply();
              }

              @Override
              protected void onPause() {
                  super.onPause();
                  save();
              }
          }
          EOF

          cat > app/src/main/java/com/example/textkb/KbService.java <<'EOF'
          package com.example.textkb;

          import android.content.SharedPreferences;
          import android.graphics.Color;
          import android.inputmethodservice.InputMethodService;
          import android.os.Handler;
          import android.os.Looper;
          import android.view.KeyEvent;
          import android.view.View;
          import android.view.ViewGroup;
          import android.view.inputmethod.EditorInfo;
          import android.view.inputmethod.InputConnection;
          import android.view.inputmethod.InputMethodManager;
          import android.widget.Button;
          import android.widget.LinearLayout;
          import android.widget.ScrollView;
          import android.widget.Toast;

          public class KbService extends InputMethodService {
              static final int N = 50;
              final int[] COUNTS = {1, 5, 10, 20, 50, 100};
              final int[] DELAYS = {500, 1000, 2000, 5000};
              int ci = 2, di = 1, last = -1, remaining = 0;
              boolean enter = false, running = false;
              final String[] texts = new String[N];
              final Button[] btns = new Button[N];
              Button enterBtn, countBtn, delayBtn, repeatBtn;
              final Handler h = new Handler(Looper.getMainLooper());

              final Runnable tick = new Runnable() {
                  @Override
                  public void run() {
                      if (!running) return;
                      sendOne(texts[last]);
                      remaining--;
                      if (remaining > 0) {
                          refresh();
                          h.postDelayed(this, DELAYS[di]);
                      } else {
                          stopRepeat();
                      }
                  }
              };

              @Override
              public void onCreate() {
                  super.onCreate();
                  loadTexts();
              }

              @Override
              public boolean onEvaluateFullscreenMode() {
                  return false;
              }

              int dp(int v) {
                  return (int) (v * getResources().getDisplayMetrics().density + 0.5f);
              }

              Button mk(String s) {
                  Button b = new Button(this);
                  b.setText(s);
                  b.setAllCaps(false);
                  b.setTextSize(11);
                  b.setTextColor(Color.WHITE);
                  b.setBackgroundColor(Color.parseColor("#3C4043"));
                  b.setPadding(dp(2), 0, dp(2), 0);
                  b.setMinHeight(0);
                  b.setMinimumHeight(0);
                  b.setMinWidth(0);
                  b.setMinimumWidth(0);
                  LinearLayout.LayoutParams lp = new LinearLayout.LayoutParams(0, dp(44), 1f);
                  lp.setMargins(dp(2), dp(2), dp(2), dp(2));
                  b.setLayoutParams(lp);
                  return b;
              }

              LinearLayout row() {
                  LinearLayout r = new LinearLayout(this);
                  r.setOrientation(LinearLayout.HORIZONTAL);
                  return r;
              }

              String label(int i) {
                  String t = texts[i] == null ? "" : texts[i].replace("\n", " ");
                  if (t.isEmpty()) return (i + 1) + "\n—";
                  return (i + 1) + "\n" + (t.length() > 9 ? t.substring(0, 9) + "…" : t);
              }

              void loadTexts() {
                  SharedPreferences sp = getSharedPreferences("kb", MODE_PRIVATE);
                  for (int i = 0; i < N; i++) {
                      texts[i] = sp.getString("t" + i, "");
                      if (btns[i] != null) btns[i].setText(label(i));
                  }
              }

              @Override
              public View onCreateInputView() {
                  LinearLayout root = new LinearLayout(this);
                  root.setOrientation(LinearLayout.VERTICAL);
                  root.setBackgroundColor(Color.parseColor("#202124"));
                  root.setPadding(dp(2), dp(2), dp(2), dp(2));

                  LinearLayout bar = row();
                  Button sw = mk("⌨");
                  sw.setOnClickListener(v -> ((InputMethodManager) getSystemService(INPUT_METHOD_SERVICE)).showInputMethodPicker());
                  Button del = mk("⌫");
                  del.setOnClickListener(v -> {
                      InputConnection ic = getCurrentInputConnection();
                      if (ic != null) ic.deleteSurroundingText(1, 0);
                  });
                  enterBtn = mk("");
                  enterBtn.setOnClickListener(v -> {
                      enter = !enter;
                      refresh();
                  });
                  bar.addView(sw);
                  bar.addView(del);
                  bar.addView(enterBtn);

                  LinearLayout bar2 = row();
                  countBtn = mk("");
                  countBtn.setOnClickListener(v -> {
                      ci = (ci + 1) % COUNTS.length;
                      refresh();
                  });
                  delayBtn = mk("");
                  delayBtn.setOnClickListener(v -> {
                      di = (di + 1) % DELAYS.length;
                      refresh();
                  });
                  repeatBtn = mk("");
                  repeatBtn.setOnClickListener(v -> startRepeat());
                  Button stop = mk("■ стоп");
                  stop.setOnClickListener(v -> stopRepeat());
                  bar2.addView(countBtn);
                  bar2.addView(delayBtn);
                  bar2.addView(repeatBtn);
                  bar2.addView(stop);

                  root.addView(bar);
                  root.addView(bar2);

                  ScrollView sv = new ScrollView(this);
                  sv.setLayoutParams(new LinearLayout.LayoutParams(ViewGroup.LayoutParams.MATCH_PARENT, dp(176)));
                  LinearLayout grid = new LinearLayout(this);
                  grid.setOrientation(LinearLayout.VERTICAL);
                  sv.addView(grid);

                  LinearLayout r = null;
                  for (int i = 0; i < N; i++) {
                      if (i % 4 == 0) {
                          r = row();
                          grid.addView(r);
                      }
                      final int idx = i;
                      Button b = mk(label(i));
                      b.setOnClickListener(v -> insert(idx));
                      btns[i] = b;
                      r.addView(b);
                  }
                  for (int k = N % 4; k > 0 && k < 4; k++) {
                      View spacer = new View(this);
                      spacer.setLayoutParams(new LinearLayout.LayoutParams(0, dp(44), 1f));
                      r.addView(spacer);
                  }
                  root.addView(sv);

                  refresh();
                  return root;
              }

              @Override
              public void onStartInputView(EditorInfo info, boolean restarting) {
                  super.onStartInputView(info, restarting);
                  loadTexts();
              }

              @Override
              public void onFinishInputView(boolean finishingInput) {
                  super.onFinishInputView(finishingInput);
                  stopRepeat();
              }

              @Override
              public void onDestroy() {
                  h.removeCallbacks(tick);
                  super.onDestroy();
              }

              void refresh() {
                  if (enterBtn == null) return;
                  enterBtn.setText(enter ? "↵ ВКЛ" : "↵ выкл");
                  countBtn.setText("×" + COUNTS[ci]);
                  delayBtn.setText((DELAYS[di] / 1000.0) + " с");
                  repeatBtn.setText(running ? "▶ " + remaining : "▶ старт");
              }

              void insert(int i) {
                  String t = texts[i];
                  if (t == null || t.isEmpty()) return;
                  last = i;
                  sendOne(t);
              }

              void sendOne(String t) {
                  InputConnection ic = getCurrentInputConnection();
                  if (ic == null || t == null) return;
                  ic.commitText(t, 1);
                  if (enter) {
                      EditorInfo ei = getCurrentInputEditorInfo();
                      int act = ei != null ? (ei.imeOptions & EditorInfo.IME_MASK_ACTION) : 0;
                      if (act == EditorInfo.IME_ACTION_SEND) {
                          ic.performEditorAction(EditorInfo.IME_ACTION_SEND);
                      } else {
                          ic.sendKeyEvent(new KeyEvent(KeyEvent.ACTION_DOWN, KeyEvent.KEYCODE_ENTER));
                          ic.sendKeyEvent(new KeyEvent(KeyEvent.ACTION_UP, KeyEvent.KEYCODE_ENTER));
                      }
                  }
              }

              void startRepeat() {
                  if (last < 0 || texts[last] == null || texts[last].isEmpty()) {
                      Toast.makeText(this, "Сначала нажми на текст", Toast.LENGTH_SHORT).show();
                      return;
                  }
                  h.removeCallbacks(tick);
                  remaining = COUNTS[ci];
                  running = true;
                  refresh();
                  h.post(tick);
              }

              void stopRepeat() {
                  h.removeCallbacks(tick);
                  running = false;
                  remaining = 0;
                  refresh();
              }
          }
          EOF

      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Build
        run: gradle assembleDebug --no-daemon

      - uses: actions/upload-artifact@v4
        with:
          name: TextKeyboard-apk
          path: app/build/outputs/apk/debug/app-debug.apk

      - uses: softprops/action-gh-release@v2
        with:
          tag_name: v${{ github.run_number }}
          name: Build ${{ github.run_number }}
          files: app/build/outputs/apk/debug/app-debug.apk
