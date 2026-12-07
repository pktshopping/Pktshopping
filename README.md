
## settings.gradle

```
pluginManagement {
    repositories { google(); mavenCentral(); gradlePluginPortal() }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories { google(); mavenCentral() }
}
rootProject.name = "PKTShopping"
include ':app'
```

## build.gradle

```
plugins {
    id 'com.android.application' version '8.7.3' apply false
    id 'org.jetbrains.kotlin.android' version '2.0.21' apply false
}
```

## gradle.properties

```
org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
android.useAndroidX=true
android.nonTransitiveRClass=true
```

## app/build.gradle

```
plugins {
    id 'com.android.application'
    id 'org.jetbrains.kotlin.android'
}
android {
    namespace 'com.pktvlogs.shopping'
    compileSdk 35
    defaultConfig {
        applicationId "com.pktvlogs.shopping"
        minSdk 24
        targetSdk 35
        versionCode 1
        versionName "1.0"
    }
    signingConfigs {
        release {
            def ks = System.getenv("KEYSTORE_FILE")
            if (ks) {
                storeFile file(ks)
                storePassword System.getenv("KEYSTORE_PASSWORD")
                keyAlias System.getenv("KEY_ALIAS")
                keyPassword System.getenv("KEY_PASSWORD")
            }
        }
    }
    buildTypes {
        release {
            minifyEnabled false
            if (System.getenv("KEYSTORE_FILE")) signingConfig signingConfigs.release
        }
    }
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_17
        targetCompatibility JavaVersion.VERSION_17
    }
    kotlinOptions { jvmTarget = '17' }
}
```

## app/src/main/AndroidManifest.xml

```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application
        android:label="PKT Shopping"
        android:theme="@android:style/Theme.Material.Light.DarkActionBar"
        android:allowBackup="true">
        <activity android:name=".MainActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>
        </activity>
    </application>
    <queries>
        <package android:name="com.whatsapp"/>
        <package android:name="com.whatsapp.w4b"/>
    </queries>
</manifest>
```

## app/src/main/java/com/pktvlogs/shopping/MainActivity.kt

```
package com.pktvlogs.shopping

import android.app.Activity
import android.content.Intent
import android.graphics.Color
import android.net.Uri
import android.os.Bundle
import android.view.Gravity
import android.view.View
import android.widget.*

class Product(val en: String, val ta: String, val price: Int)

class MainActivity : Activity() {

    // ====== INGA MAATHUNGA ======
    private val whatsappNumber = "919123561239"
    private val products = listOf(
        Product("Rice 1kg", "அரிசி 1 கிலோ", 60),
        Product("Toor Dal 1kg", "துவரம் பருப்பு 1 கிலோ", 140),
        Product("Sunflower Oil 1L", "சூரியகாந்தி எண்ணெய் 1 லி", 130),
        Product("Sugar 1kg", "சர்க்கரை 1 கிலோ", 45),
        Product("Tea Powder 250g", "தேயிலை தூள் 250 கி", 110)
    )
    // =============================

    private var tamil = true
    private val cart = HashMap<Int, Int>()
    private lateinit var root: LinearLayout

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        render()
    }

    private fun t(en: String, ta: String) = if (tamil) ta else en
    private fun dp(v: Int) = (v * resources.displayMetrics.density).toInt()

    private fun render() {
        val scroll = ScrollView(this)
        root = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setPadding(dp(16), dp(16), dp(16), dp(16))
        }
        scroll.addView(root)
        setContentView(scroll)

        root.addView(TextView(this).apply {
            text = "PKT Shopping"
            textSize = 24f
            setTextColor(Color.parseColor("#1B5E20"))
        })
        root.addView(Button(this).apply {
            text = if (tamil) "English" else "தமிழ்"
            setOnClickListener { tamil = !tamil; render() }
        })

        products.forEachIndexed { i, p ->
            val row = LinearLayout(this).apply {
                orientation = LinearLayout.HORIZONTAL
                gravity = Gravity.CENTER_VERTICAL
                setPadding(0, dp(10), 0, dp(10))
            }
            val name = TextView(this).apply {
                text = "${t(p.en, p.ta)}\n₹${p.price}"
                textSize = 16f
                layoutParams = LinearLayout.LayoutParams(0, LinearLayout.LayoutParams.WRAP_CONTENT, 1f)
            }
            val qty = TextView(this).apply {
                text = (cart[i] ?: 0).toString()
                textSize = 18f
                setPadding(dp(12), 0, dp(12), 0)
            }
            val minus = Button(this).apply {
                text = "-"
                setOnClickListener {
                    val q = (cart[i] ?: 0)
                    if (q > 0) { cart[i] = q - 1; qty.text = (q - 1).toString(); updateTotal() }
                }
            }
            val plus = Button(this).apply {
                text = "+"
                setOnClickListener {
                    val q = (cart[i] ?: 0) + 1
                    cart[i] = q; qty.text = q.toString(); updateTotal()
                }
            }
            row.addView(name); row.addView(minus); row.addView(qty); row.addView(plus)
            root.addView(row)
        }

        root.addView(TextView(this).apply { id = View.generateViewId(); tag = "total"; textSize = 18f; setPadding(0, dp(16), 0, dp(8)) })
        root.addView(EditText(this).apply { tag = "addr"; hint = t("Name & delivery address", "பெயர் & முகவரி") })
        root.addView(Button(this).apply {
            text = t("Order on WhatsApp", "WhatsApp-ல் ஆர்டர் செய்")
            setBackgroundColor(Color.parseColor("#25D366"))
            setTextColor(Color.WHITE)
            setOnClickListener { order() }
        })
        updateTotal()
    }

    private fun total() = cart.entries.sumOf { products[it.key].price * it.value }

    private fun updateTotal() {
        root.findViewWithTag<TextView>("total")?.text = t("Total: ₹", "மொத்தம்: ₹") + total()
    }

    private fun order() {
        if (total() == 0) {
            Toast.makeText(this, t("Add items first", "முதலில் பொருட்களை சேர்க்கவும்"), Toast.LENGTH_SHORT).show()
            return
        }
        val addr = root.findViewWithTag<EditText>("addr")?.text.toString()
        val sb = StringBuilder("PKT Shopping Order\n\n")
        cart.entries.filter { it.value > 0 }.forEach {
            val p = products[it.key]
            sb.append("${p.en} x ${it.value} = ₹${p.price * it.value}\n")
        }
        sb.append("\nTotal: ₹${total()}\nAddress: $addr")
        val uri = Uri.parse("https://wa.me/$whatsappNumber?text=" + Uri.encode(sb.toString()))
        startActivity(Intent(Intent.ACTION_VIEW, uri))
    }
}
```

## .github/workflows/build.yml

```
name: Build
on:
  workflow_dispatch:
  push:
    branches: [main]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: 8.9
      - name: Build debug APK
        run: gradle assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: PKTShopping-apk
          path: app/build/outputs/apk/debug/app-debug.apk
```
