name: Buat APK Claraa
on:
  push:
  workflow_dispatch:
permissions:
  contents: write
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: '17' }
      - uses: gradle/actions/setup-gradle@v4
        with: { gradle-version: '8.7' }
      - name: Tulis proyek
        run: |
          mkdir -p app/src/main/java/id/claraa/panel app/src/main/res/drawable
          cat > settings.gradle <<'E'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          include ':app'
          E
          cat > app/build.gradle <<'E'
          plugins { id 'com.android.application' version '8.5.2' }
          android {
              namespace 'id.claraa.panel'
              compileSdk 34
              defaultConfig { applicationId 'id.claraa.panel'; minSdk 24; targetSdk 34; versionCode 1; versionName '1.0' }
          }
          E
          cat > app/src/main/AndroidManifest.xml <<'E'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
            <uses-permission android:name="android.permission.INTERNET"/>
            <application android:label="Claraa Panel" android:icon="@drawable/ikon" android:usesCleartextTraffic="true"
                android:theme="@android:style/Theme.Material.NoActionBar">
              <activity android:name=".MainActivity" android:exported="true" android:windowSoftInputMode="adjustResize"
                  android:configChanges="orientation|screenSize|keyboardHidden">
                <intent-filter>
                  <action android:name="android.intent.action.MAIN"/>
                  <category android:name="android.intent.category.LAUNCHER"/>
                </intent-filter>
              </activity>
            </application>
          </manifest>
          E
          cat > app/src/main/res/drawable/ikon.xml <<'E'
          <vector xmlns:android="http://schemas.android.com/apk/res/android" android:width="108dp" android:height="108dp" android:viewportWidth="108" android:viewportHeight="108">
            <path android:fillColor="#180E28" android:pathData="M0,0h108v108h-108z"/>
            <path android:fillColor="#E25ADC" android:pathData="M54,22a14,14 0,1 1,-0.1 0z M54,58a14,14 0,1 1,-0.1 0z M36,31a14,14 0,1 1,-0.1 0z M72,31a14,14 0,1 1,-0.1 0z M36,49a14,14 0,1 1,-0.1 0z M72,49a14,14 0,1 1,-0.1 0z"/>
            <path android:fillColor="#FFE082" android:pathData="M54,43a11,11 0,1 1,-0.1 0z"/>
          </vector>
          E
          cat > app/src/main/java/id/claraa/panel/MainActivity.java <<'E'
          package id.claraa.panel;

          import android.app.Activity;
          import android.content.Intent;
          import android.net.Uri;
          import android.os.Bundle;
          import android.webkit.*;

          public class MainActivity extends Activity {
              static final String ALAMAT = "http://localhost:3000/";
              WebView web;
              ValueCallback<Uri[]> pilihan;

              @Override protected void onCreate(Bundle b) {
                  super.onCreate(b);
                  web = new WebView(this);
                  setContentView(web);
                  WebSettings s = web.getSettings();
                  s.setJavaScriptEnabled(true);
                  s.setDomStorageEnabled(true);
                  s.setMediaPlaybackRequiresUserGesture(false);
                  web.setWebViewClient(new WebViewClient() {
                      @Override public boolean shouldOverrideUrlLoading(WebView v, WebResourceRequest r) {
                          if ("localhost".equals(r.getUrl().getHost())) return false;
                          if (!r.isForMainFrame()) return false;
                          try { startActivity(new Intent(Intent.ACTION_VIEW, r.getUrl())); } catch (Exception e) { }
                          return true;
                      }
                      @Override public void onReceivedError(WebView v, WebResourceRequest r, WebResourceError e) {
                          if (r.isForMainFrame()) v.loadData("<body style='background:#180e28;color:#fff;font:18px sans-serif;text-align:center;padding-top:35%'>Bot belum menyala.<br>Jalankan di Termux dulu.<br><br><a style='color:#f0abfc' href='" + ALAMAT + "'>Coba lagi</a></body>", "text/html", "utf-8");
                      }
                  });
                  web.setWebChromeClient(new WebChromeClient() {
                      @Override public boolean onShowFileChooser(WebView v, ValueCallback<Uri[]> cb, FileChooserParams p) {
                          if (pilihan != null) pilihan.onReceiveValue(null);
                          pilihan = cb;
                          try { startActivityForResult(p.createIntent(), 1); } catch (Exception e) { pilihan = null; return false; }
                          return true;
                      }
                  });
                  web.loadUrl(ALAMAT);
              }

              @Override protected void onActivityResult(int kode, int hasil, Intent data) {
                  if (kode == 1 && pilihan != null) {
                      pilihan.onReceiveValue(WebChromeClient.FileChooserParams.parseResult(hasil, data));
                      pilihan = null;
                  }
              }

              @Override public void onBackPressed() {
                  if (web.canGoBack()) web.goBack(); else moveTaskToBack(true);
              }
          }
          E
      - name: Rakit APK
        run: |
          gradle assembleDebug --no-daemon
          cp app/build/outputs/apk/debug/app-debug.apk claraa-panel.apk
      - name: Terbitkan APK
        env:
          GH_TOKEN: ${{ github.token }}
        run: gh release create "apk-${{ github.run_number }}" claraa-panel.apk --repo "${{ github.repository }}" --target "${{ github.sha }}" --title "Claraa Panel APK" --notes "Unduh claraa-panel.apk"
