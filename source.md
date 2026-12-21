# Luma Keyboard

## settings.gradle.kts

```kotlin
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

rootProject.name = "LumaKeyboard"
include(":app")
```

## build.gradle.kts

```kotlin
plugins {
    id("com.android.application") version "8.7.3" apply false
    id("org.jetbrains.kotlin.android") version "2.0.21" apply false
}
```

## app/build.gradle.kts

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.luma.keyboard"
    compileSdk = 35

    defaultConfig {
        applicationId = "com.luma.keyboard"
        minSdk = 26
        targetSdk = 35
        versionCode = 2
        versionName = "2.0"
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }

    kotlinOptions {
        jvmTarget = "17"
    }
}
```

## AndroidManifest.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.VIBRATE" />

    <application
        android:label="Luma Keyboard"
        android:allowBackup="false"
        android:theme="@android:style/Theme.Material.NoActionBar">

        <activity
            android:name=".MainActivity"
            android:exported="true">

            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>

        </activity>

        <service
            android:name=".LumaKeyboard"
            android:exported="true"
            android:label="Luma Keyboard"
            android:permission="android.permission.BIND_INPUT_METHOD">

            <intent-filter>
                <action android:name="android.view.InputMethod" />
            </intent-filter>

            <meta-data
                android:name="android.view.im"
                android:resource="@xml/method" />

        </service>

    </application>
</manifest>
```

## method.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<input-method
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:settingsActivity="com.luma.keyboard.MainActivity">

    <subtype
        android:imeSubtypeLocale="ru_RU"
        android:imeSubtypeMode="keyboard"
        android:label="@string/app_name" />

</input-method>
```

## Languages.kt

```kotlin
package com.luma.keyboard

data class KeyboardLanguage(
    val name: String,
    val code: String,
    val rows: List<String>
)

object Languages {
    val all = listOf(
        KeyboardLanguage(
            "Русский", "ru",
            listOf("йцукенгшщзхъ", "фывапролджэ", "ячсмитьбюё")
        ),
        KeyboardLanguage(
            "English", "en",
            listOf("qwertyuiop", "asdfghjkl", "zxcvbnm")
        ),
        KeyboardLanguage(
            "Українська", "uk",
            listOf("йцукенгшщзхї", "фівапролджє", "ячсмитьбюґ")
        ),
        KeyboardLanguage(
            "Беларуская", "be",
            listOf("йцукенгшўзх", "фывапролджэ", "ячсмітьбюё")
        ),
        KeyboardLanguage(
            "Қазақша", "kk",
            listOf("әіңғүұқөһ", "йцукенгшщзхъ", "фывапролджэ", "ячсмитьбюё")
        ),
        KeyboardLanguage(
            "Deutsch", "de",
            listOf("qwertzuiopü", "asdfghjklöä", "yxcvbnmß")
        ),
        KeyboardLanguage(
            "Français", "fr",
            listOf("azertyuiop", "qsdfghjklm", "wxcvbn", "éèêëàâçîïôùûü")
        ),
        KeyboardLanguage(
            "Español", "es",
            listOf("qwertyuiop", "asdfghjklñ", "zxcvbnm", "áéíóúü¿¡")
        ),
        KeyboardLanguage(
            "Italiano", "it",
            listOf("qwertyuiop", "asdfghjkl", "zxcvbnm", "àèéìòù")
        ),
        KeyboardLanguage(
            "Türkçe", "tr",
            listOf("qwertyuıopğü", "asdfghjklşi", "zxcvbnmöç")
        ),
        KeyboardLanguage(
            "Polski", "pl",
            listOf("qwertyuiop", "asdfghjkl", "zxcvbnm", "ąćęłńóśźż")
        ),
        KeyboardLanguage(
            "Português", "pt",
            listOf("qwertyuiop", "asdfghjklç", "zxcvbnm", "áàâãéêíóôõú")
        ),
        KeyboardLanguage(
            "العربية", "ar",
            listOf("ضصثقفغعهخحجد", "شسيبلاتنمكط", "ئءؤرلىةوزظ", "أإآىَُِّْ")
        ),
        KeyboardLanguage(
            "עברית", "he",
            listOf("קראטוןםפ", "שדגכעיחלךף", "זסבהנמצתץ")
        ),
        KeyboardLanguage(
            "Ελληνικά", "el",
            listOf("ςερτυθιοπ", "ασδφγηξκλ", "ζχψωβνμ", "άέήίόύώϊϋ")
        ),
        KeyboardLanguage(
            "Română", "ro",
            listOf("qwertyuiop", "asdfghjkl", "zxcvbnm", "ăâîșț")
        ),
        KeyboardLanguage(
            "Čeština", "cs",
            listOf("qwertzuiop", "asdfghjkl", "yxcvbnm", "ěščřžýáíéúůďťň")
        ),
        KeyboardLanguage(
            "Svenska", "sv",
            listOf("qwertyuiopå", "asdfghjklöä", "zxcvbnm")
        )
    )
}
```

## MainActivity.kt

```kotlin
package com.luma.keyboard

import android.app.Activity
import android.content.Intent
import android.graphics.Color
import android.graphics.Typeface
import android.graphics.drawable.GradientDrawable
import android.os.Bundle
import android.provider.Settings
import android.view.Gravity
import android.view.inputmethod.InputMethodManager
import android.widget.EditText
import android.widget.LinearLayout
import android.widget.ScrollView
import android.widget.TextView

class MainActivity : Activity() {

    private fun dp(value: Int): Int =
        (value * resources.displayMetrics.density).toInt()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val root = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            gravity = Gravity.CENTER
            setPadding(dp(24), dp(48), dp(24), dp(48))
            setBackgroundColor(Color.parseColor("#202124"))
        }

        fun label(value: String, size: Float, bold: Boolean = false) {
            root.addView(TextView(this).apply {
                text = value
                textSize = size
                gravity = Gravity.CENTER
                setTextColor(Color.WHITE)
                setPadding(0, dp(8), 0, dp(8))
                if (bold) typeface = Typeface.DEFAULT_BOLD
            })
        }

        fun button(title: String, action: () -> Unit) {
            val view = TextView(this).apply {
                text = title
                textSize = 17f
                gravity = Gravity.CENTER
                setTextColor(Color.WHITE)
                background = GradientDrawable().apply {
                    cornerRadius = dp(14).toFloat()
                    setColor(Color.parseColor("#55565A"))
                }
                setOnClickListener { action() }
            }

            root.addView(
                view,
                LinearLayout.LayoutParams(
                    LinearLayout.LayoutParams.MATCH_PARENT,
                    dp(58)
                ).apply {
                    topMargin = dp(12)
                }
            )
        }

        label("✦", 54f)
        label("Luma Keyboard", 30f, true)
        label("Твоя клавиатура. Твой стиль.", 16f)

        button("1. Включить клавиатуру") {
            startActivity(Intent(Settings.ACTION_INPUT_METHOD_SETTINGS))
        }

        button("2. Выбрать Luma 
