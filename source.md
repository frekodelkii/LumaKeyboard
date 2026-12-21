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
        versionCode = 1
        versionName = "1.0"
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

    <uses-permission android:name="android.permission.VIBRATE"/>

    <application
        android:label="Luma Keyboard"
        android:allowBackup="false"
        android:theme="@android:style/Theme.Material.NoActionBar">

        <activity
            android:name=".MainActivity"
            android:exported="true">

            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>

        </activity>

        <service
            android:name=".LumaKeyboard"
            android:exported="true"
            android:label="Luma Keyboard"
            android:permission="android.permission.BIND_INPUT_METHOD">

            <intent-filter>
                <action android:name="android.view.InputMethod"/>
            </intent-filter>

            <meta-data
                android:name="android.view.im"
                android:resource="@xml/method"/>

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
        android:label="@string/app_name"/>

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
            listOf(
                "йцукенгшщзхъ",
                "фывапролджэ",
                "ячсмитьбюё"
            )
        ),

        KeyboardLanguage(
            "English", "en",
            listOf(
                "qwertyuiop",
                "asdfghjkl",
                "zxcvbnm"
            )
        ),

        KeyboardLanguage(
            "Українська", "uk",
            listOf(
                "йцукенгшщзхї",
                "фівапролджє",
                "ячсмитьбюґ"
            )
        ),

        KeyboardLanguage(
            "Беларуская", "be",
            listOf(
                "йцукенгшўзх",
                "фывапролджэ",
                "ячсмітьбюё"
            )
        ),

        KeyboardLanguage(
            "Қазақша", "kk",
            listOf(
                "әіңғүұқөһ",
                "йцукенгшщзхъ",
                "фывапролджэ",
                "ячсмитьбюё"
            )
        ),

        KeyboardLanguage(
            "Deutsch", "de",
            listOf(
                "qwertzuiopü",
                "asdfghjklöä",
                "yxcvbnmß"
            )
        ),

        KeyboardLanguage(
            "Français", "fr",
            listOf(
                "azertyuiop",
                "qsdfghjklm",
                "wxcvbn",
                "éèêëàâçîïôùûü"
            )
        ),

        KeyboardLanguage(
            "Español", "es",
            listOf(
                "qwertyuiop",
                "asdfghjklñ",
                "zxcvbnm",
                "áéíóúü¿¡"
            )
        ),

        KeyboardLanguage(
            "Italiano", "it",
            listOf(
                "qwertyuiop",
                "asdfghjkl",
                "zxcvbnm",
                "àèéìòù"
            )
        ),

        KeyboardLanguage(
            "Türkçe", "tr",
            listOf(
                "qwertyuıopğü",
                "asdfghjklşi",
                "zxcvbnmöç"
            )
        ),

        KeyboardLanguage(
            "Polski", "pl",
            listOf(
                "qwertyuiop",
                "asdfghjkl",
                "zxcvbnm",
                "ąćęłńóśźż"
            )
        ),

        KeyboardLanguage(
            "Português", "pt",
            listOf(
                "qwertyuiop",
                "asdfghjklç",
                "zxcvbnm",
                "áàâãéêíóôõú"
            )
        ),

        KeyboardLanguage(
            "العربية", "ar",
            listOf(
                "ضصثقفغعهخحجد",
                "شسيبلاتنمكط",
                "ئءؤرلىةوزظ",
                "أإآىَُِّْ"
            )
        ),

        KeyboardLanguage(
            "עברית", "he",
            listOf(
                "קראטוןםפ",
                "שדגכעיחלךף",
                "זסבהנמצתץ"
            )
        ),

        KeyboardLanguage(
            "Ελληνικά", "el",
            listOf(
                "ςερτυθιοπ",
                "ασδφγηξκλ",
                "ζχψωβνμ",
                "άέήίόύώϊϋ"
            )
        ),

        KeyboardLanguage(
            "Română", "ro",
            listOf(
                "qwertyuiop",
                "asdfghjkl",
                "zxcvbnm",
                "ăâîșț"
            )
        ),

        KeyboardLanguage(
            "Čeština", "cs",
            listOf(
                "qwertzuiop",
                "asdfghjkl",
                "yxcvbnm",
                "ěščřžýáíéúůďťň"
            )
        ),

        KeyboardLanguage(
            "Svenska", "sv",
            listOf(
                "qwertyuiopå",
                "asdfghjklöä",
                "zxcvbnm"
            )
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
import android.widget.LinearLayout
import android.widget.TextView
import android.widget.ScrollView
import android.widget.EditText

class MainActivity : Activity() {

    private fun dp(value: Int): Int {
        return (value * resources.displayMetrics.density).toInt()
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val root = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            gravity = Gravity.CENTER
            setPadding(dp(24), dp(60), dp(24), dp(48))
            setBackgroundColor(Color.parseColor("#101018"))
        }

        fun text(
            value: String,
            size: Float,
            color: String,
            bold: Boolean = false
        ) {
            root.addView(TextView(this).apply {
                this.text = value
                textSize = size
                gravity = Gravity.CENTER
                setTextColor(Color.parseColor(color))
                setPadding(0, dp(8), 0, dp(8))

                if (bold) {
                    typeface = Typeface.DEFAULT_BOLD
                }
            })
        }

        fun button(
            label: String,
            color: String,
            action: () -> Unit
        ) {
            val view = TextView(this).apply {
                text = label
                textSize = 17f
                gravity = Gravity.CENTER
                typeface = Typeface.DEFAULT_BOLD
                setTextColor(Color.WHITE)

                background = GradientDrawable().apply {
                    cornerRadius = dp(22).toFloat()
                    setColor(Color.parseColor(color))
                }

                setOnClickListener {
                    action()
                }
            }

            root.addView(
                view,
                LinearLayout.LayoutParams(
                    LinearLayout.LayoutParams.MATCH_PARENT,
                    dp(64)
                ).apply {
                    topMargin = dp(14)
                }
            )
        }

        text("✦", 74f, "#BCA5FF")
        text("Luma", 46f, "#FFFFFF", true)
        text("KEYBOARD", 15f, "#AF94FF", true)

        text(
            "Клавиатура, которую приятно использовать",
            17f,
            "#B7B5CB"
        )

        text(
            "18 языков  •  8 тем  •  Без рекламы",
            14f,
            "#A59EC2"
        )

        button(
            "1. Включить клавиатуру",
            "#7857E8"
        ) {
            startActivity(
                Intent(Settings.ACTION_INPUT_METHOD_SETTINGS)
            )
        }

        button(
            "2. Выбрать Luma Keyboard",
            "#37334F"
        ) {
            getSystemService(
                InputMethodManager::class.java
            )?.showInputMethodPicker()
        }

        text(
            "\nПопробуй свою клавиатуру",
            16f,
            "#D8CCFF"
        )

        val testField = EditText(this).apply {
            hint = "Напиши что-нибудь..."
            textSize = 17f
            setTextColor(Color.WHITE)
            setHintTextColor(Color.parseColor("#8D87A6"))
            setPadding(dp(18), dp(16), dp(18), dp(16))
            minLines = 2
            isSaveEnabled = false

            background = GradientDrawable().apply {
                cornerRadius = dp(18).toFloat()
                setColor(Color.parseColor("#242333"))
            }
        }

        root.addView(
            testField,
            LinearLayout.LayoutParams(
                LinearLayout.LayoutParams.MATCH_PARENT,
                LinearLayout.LayoutParams.WRAP_CONTENT
            )
        )

        text(
            "\n🔒 Работает без интернета",
            15f,
            "#BCA5FF"
        )

        text(
            "Luma Keyboard 1.0",
            12f,
            "#88849C"
        )

        setContentView(
            ScrollView(this).apply {
                isFillViewport = true
                addView(root)
            }
        )
    }
}
```

## LumaKeyboard.kt

```kotlin
package com.luma.keyboard

import android.content.ClipboardManager
import android.graphics.Color
import android.graphics.Typeface
import android.graphics.drawable.GradientDrawable
import android.graphics.drawable.StateListDrawable
import android.inputmethodservice.InputMethodService
import android.os.Handler
import android.os.Looper
import android.os.VibrationEffect
import android.os.Vibrator
import android.text.InputType
import android.view.Gravity
import android.view.KeyEvent
import android.view.MotionEvent
import android.view.View
import android.view.inputmethod.EditorInfo
import android.widget.LinearLayout
import android.widget.TextView
import java.util.Locale
import kotlin.math.abs

class LumaKeyboard : InputMethodService() {

    data class Palette(
        val name: String,
        val background: String,
        val key: String,
        val special: String,
        val accent: String,
        val text: String
    )

    private val themes = listOf(

        Palette(
            "Lavender",
            "#171620",
            "#302E3E",
            "#423B58",
            "#8560E9",
            "#F7F3FF"
        ),

        Palette(
            "AMOLED",
            "#000000",
            "#191919",
            "#292929",
            "#7251D6",
            "#FFFFFF"
        ),

        Palette(
            "Cloud",
            "#E9EAF2",
            "#FFFFFF",
            "#D4D5E4",
            "#6750CC",
            "#242333"
        ),

        Palette(
            "Ocean",
            "#0C1928",
            "#19334B",
            "#234A68",
            "#087CB8",
            "#EDF8FF"
        ),

        Palette(
            "Sakura",
            "#21161F",
            "#402837",
            "#58394D",
            "#AD457B",
            "#FFF0F8"
        ),

        Palette(
            "Matcha",
            "#11221B",
            "#213D30",
            "#305140",
            "#327859",
            "#E5FFEB"
        ),

        Palette(
            "Cherry",
            "#210F15",
            "#401D28",
            "#572936",
            "#B93257",
            "#FFF1F4"
        ),

        Palette(
            "Midnight",
            "#100E24",
            "#242044",
            "#36305C",
            "#6357D8",
            "#F2EFFF"
        )
    )

    private lateinit var root: LinearLayout

    private val prefs by lazy {
        getSharedPreferences("luma", MODE_PRIVATE)
    }

    private val handler = Handler(Looper.getMainLooper())

    private var languageIndex = 0
    private var themeIndex = 0

    private var shifted = false
    private var capsLock = false

    private var vibration = true
    private var numberRow = true

    private var keyHeight = 50
    private var lastShift = 0L

    private var page = "letters"
    private var deleting = false

    private val palette: Palette
        get() = themes[themeIndex]

    private val language: KeyboardLanguage
        get() = Languages.all[languageIndex]

    private fun dp(value: Int): Int {
        return (value * resources.displayMetrics.density).toInt()
    }

    private fun color(value: String): Int {
        return Color.parseColor(value)
    }

    override fun onCreateInputView(): View {

        languageIndex = prefs.getInt("language", 0)
            .coerceIn(0, Languages.all.lastIndex)

        themeIndex = prefs.getInt("theme", 0)
            .coerceIn(0, themes.lastIndex)

        vibration = prefs.getBoolean("vibration", true)
        numberRow = prefs.getBoolean("numbers", true)

        keyHeight = prefs.getInt("height", 50)
            .coerceIn(38, 66)

        root = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            layoutDirection = View.LAYOUT_DIRECTION_LTR
            setPadding(dp(3), dp(4), dp(3), dp(5))
        }

        render()
        return root
    }

    override fun onStartInputView(
        info: EditorInfo?,
        restarting: Boolean
    ) {
        super.onStartInputView(info, restarting)

        shifted = false
        capsLock = false

        val inputClass =
            (info?.inputType ?: 0) and InputType.TYPE_MASK_CLASS

        page = when (inputClass) {

            InputType.TYPE_CLASS_NUMBER,
            InputType.TYPE_CLASS_PHONE,
            InputType.TYPE_CLASS_DATETIME -> "numeric"

            else -> "letters"
        }

        if (::root.isInitialized) render()
    }

    override fun onEvaluateFullscreenMode(): Boolean {
        return false
    }

    private fun save() {
        prefs.edit()
            .putInt("language", languageIndex)
            .putInt("theme", themeIndex)
            .putInt("height", keyHeight)
            .putBoolean("numbers", numberRow)
            .putBoolean("vibration", vibration)
            .apply()
    }

    private fun row(height: Int = keyHeight): LinearLayout {

        val line = LinearLayout(this).apply {
            orientation = LinearLayout.HORIZONTAL
            gravity = Gravity.CENTER
        }

        root.addView(
            line,
            LinearLayout.LayoutParams(
                LinearLayout.LayoutParams.MATCH_PARENT,
                dp(height)
            )
        )

        return line
    }

    private fun shape(
        backgroundColor: String
    ): GradientDrawable {

        return GradientDrawable().apply {
            cornerRadius = dp(11).toFloat()
            setColor(color(backgroundColor))
        }
    }

    private fun keyBackground(
        background: String
    ): StateListDrawable {

        return StateListDrawable().apply {

            addState(
                intArrayOf(android.R.attr.state_pressed),
                shape(palette.accent)
            )

            addState(
                intArrayOf(),
                shape(background)
            )
        }
    }

    private fun key(
        row: LinearLayout,
        label: String,
        weight: Float = 1f,
        background: String = palette.key,
        size: Float = 20f,
        action: () -> Unit
    ): TextView {

        val button = TextView(this).apply {
            text = label
            textSize = size
            gravity = Gravity.CENTER
            includeFontPadding = false
            isSingleLine = true
            isClickable = true
            isFocusable = true

            typeface = Typeface.create(
                "sans-serif-medium",
                Typeface.NORMAL
            )

            setTextColor(
                if (background == palette.accent)
                    Color.WHITE
                else
                    color(palette.text)
            )

            this.background = keyBackground(background)

            setOnClickListener {
                vibrate()
                action()
            }
        }

        row.addView(
            button,
            LinearLayout.LayoutParams(
                0,
                LinearLayout.LayoutParams.MATCH_PARENT,
                weight
            ).apply {
                setMargins(dp(2), dp(3), dp(2), dp(3))
            }
        )

        return button
    }

    @Suppress("DEPRECATION")
    private fun vibrate() {

        if (!vibration) return

        val vibrator = getSystemService(
            Vibrator::class.java
        )

        if (vibrator?.hasVibrator() == true) {
            vibrator.vibrate(
                VibrationEffect.createOneShot(12, 65)
            )
        }
    }

    private fun render() {

        stopDelete()

        root.removeAllViews()
        root.setBackgroundColor(color(palette.background))

        toolbar()

        when (page) {
            "letters" -> letters()
            "symbols" -> symbols()
            "emoji" -> emoji()
            "languages" -> languages()
            "settings" -> settings()
            "themes" -> themePicker()
            "numeric" -> numeric()
        }
    }

    private fun open(target: String) {
        page = target
        render()
    }

    private fun toolbar() {

        val line = row(43)

        key(
            line, "ABC",
            background = palette.special,
            size = 14f
        ) {
            open("letters")
        }

        key(line, "🌐", size = 19f) {
            open("languages")
        }

        key(line, "📋", size = 19f) {
            paste()
        }

        key(line, "😊", size = 19f) {
            open("emoji")
        }

        key(line, "🎨", size = 19f) {
            open("themes")
        }

        key(
            line, "⚙",
            background = palette.special,
            size = 22f
        ) {
            open("settings")
        }
    }

    private fun letters() {

        if (numberRow) {

            val digits = row(40)

            "1234567890".forEach { digit ->

                key(
                    digits,
                    digit.toString(),
                    size = 16f
                ) {
                    commit(digit.toString())
                }
            }
        }

        language.rows.forEachIndexed { index, letters ->

            val line = row()

            val controlRow = index == language.rows.lastIndex

            if (controlRow) {

                key(
                    line,
                    if (capsLock) "⇪" else "⇧",
                    weight = 1.35f,
                    background = if (shifted || capsLock)
                        palette.accent else palette.special,
                    size = 23f
                ) {
                    shift()
                }
            }

            letters.forEach { char ->

                val value = if (shifted || capsLock) {
                    char.toString().uppercase(
                        Locale.forLanguageTag(language.code)
                    )
                } else {
                    char.toString()
                }

                key(
                    line,
                    value,
                    size = when {
                        letters.length >= 13 -> 15f
                        letters.length >= 11 -> 17f
                        else -> 20f
                    }
                ) {
                    commit(value)

                    if (shifted && !capsLock) {
                        shifted = false
                        render()
                    }
                }
            }

            if (controlRow) {
                deleteKey(line)
            }
        }

        bottomBar()
    }

    private fun bottomBar() {

        val line = row(keyHeight + 4)

        key(
            line,
            if (page == "symbols") "ABC" else "?123",
            weight = 1.5f,
            background = palette.special,
            size = 15f
        ) {
            open(
                if (page == "symbols")
                    "letters" else "symbols"
            )
        }

        val globe = key(
            line,
            "🌐",
            weight = 1.1f,
            background = palette.special,
            size = 18f
        ) {
            languageIndex =
                (languageIndex + 1) % Languages.all.size

            shifted = false
            capsLock = false

            save()
            open("letters")
        }

        globe.setOnLongClickListener {
            open("languages")
            true
        }

        key(line, ",", weight = 0.8f) {
            commit(",")
        }

        val space = key(
            line,
            language.name,
            weight = 4.4f,
            size = 14f
        ) {
            commit(" ")
        }

        setupSpaceGesture(space)

        key(line, ".", weight = 0.8f) {
            commit(".")
        }

        enterKey(line)
    }

    private fun shift() {

        val now = android.os.SystemClock.uptimeMillis()

        if (capsLock) {

            capsLock = false
            shifted = false

        } else if (
            lastShift != 0L &&
            now - lastShift < 350
        ) {

            capsLock = true
            shifted = true

        } else {

            shifted = !shifted
        }

        lastShift = now
        render()
    }

    private fun commit(text: String) {
        currentInputConnection?.commitText(text, 1)
    }

    private fun deleteCharacter() {

        val connection = currentInputConnection ?: return

        val selected = connection.getSelectedText(0)

        if (!selected.isNullOrEmpty()) {

            connection.commitText("", 1)

        } else {

            val deleted = connection
                .deleteSurroundingTextInCodePoints(1, 0)

            if (!deleted) {
                sendDownUpKeyEvents(KeyEvent.KEYCODE_DEL)
            }
        }
    }

    private val repeatDelete = object : Runnable {

        override fun run() {

            if (!deleting) return

            deleteCharacter()
            handler.postDelayed(this, 65)
        }
    }

    private fun stopDelete() {
        deleting = false
        handler.removeCallbacks(repeatDelete)
    }

    private fun deleteKey(line: LinearLayout) {

        val button = key(
            line,
            "⌫",
            weight = 1.4f,
            background = palette.special,
            size = 23f
        ) {
            deleteCharacter()
        }

        button.setOnTouchListener { view, event ->

            when (event.actionMasked) {

                MotionEvent.ACTION_DOWN -> {

                    view.isPressed = true

                    vibrate()
                    deleteCharacter()

                    deleting = true

                    handler.postDelayed(
                        repeatDelete,
                        400
                    )
                }

                MotionEvent.ACTION_UP,
                MotionEvent.ACTION_CANCEL -> {

                    view.isPressed = false
                    stopDelete()
                }
            }

            true
        }
    }

    private fun setupSpaceGesture(space: TextView) {

        var previousX = 0f
        var moved = false

        space.setOnTouchListener { view, event ->

            when (event.actionMasked) {

                MotionEvent.ACTION_DOWN -> {
                    previousX = event.x
                    moved = false
                    view.isPressed = true
                }

                MotionEvent.ACTION_MOVE -> {

                    val distance = event.x - previousX
                    val threshold = dp(13)

                    if (abs(distance) >= threshold) {

                        moved = true

                        val direction =
                            if (distance > 0)
                                KeyEvent.KEYCODE_DPAD_RIGHT
                            else
                                KeyEvent.KEYCODE_DPAD_LEFT

                        val steps =
                            (abs(distance) / threshold)
                                .toInt()
                                .coerceAtMost(8)

                        repeat(steps) {
                            sendDownUpKeyEvents(direction)
                        }

                        previousX = event.x
                    }
                }

                MotionEvent.ACTION_UP -> {

                    view.isPressed = false

                    if (!moved) {
                        view.performClick()
                    }
                }

                MotionEvent.ACTION_CANCEL -> {
                    view.isPressed = false
                }
            }

            true
        }
    }

    private fun enterKey(line: LinearLayout) {

        val options = currentInputEditorInfo?.imeOptions ?: 0

        val action = options and EditorInfo.IME_MASK_ACTION

        val label = when (action) {
            EditorInfo.IME_ACTION_SEARCH -> "⌕"
            EditorInfo.IME_ACTION_SEND -> "➤"
            EditorInfo.IME_ACTION_DONE -> "✓"
            EditorInfo.IME_ACTION_NEXT -> "→"
            else -> "↵"
        }

        key(
            line,
            label,
            weight = 1.5f,
            background = palette.accent,
            size = 23f
        ) {

            val noAction =
                (options and EditorInfo.IME_FLAG_NO_ENTER_ACTION) != 0

            if (
                !noAction &&
                action != EditorInfo.IME_ACTION_NONE &&
                action != EditorInfo.IME_ACTION_UNSPECIFIED
            ) {

                val handled = currentInputConnection
                    ?.performEditorAction(action) == true

                if (!handled) commit("\n")

            } else {
                commit("\n")
            }
        }
    }

    private fun symbols() {

        val rows = listOf(
            "1234567890",
            "@#₽%&-+()",
            "*\"':;!?/",
            "[]{}<>_=\\",
            "€£¥\$~^|•"
        )

        rows.forEachIndexed { index, chars ->

            val line = row()

            chars.forEach { char ->

                key(line, char.toString()) {
                    commit(char.toString())
                }
            }

            if (index == rows.lastIndex) {
                deleteKey(line)
            }
        }

        bottomBar()
    }

    private fun numeric() {

        listOf(
            listOf("1", "2", "3"),
            listOf("4", "5", "6"),
            listOf("7", "8", "9"),
            listOf(",", "0", ".")
        ).forEach { values ->

            val line = row(58)

            values.forEach { value ->

                key(line, value, size = 24f) {
                    commit(value)
                }
            }
        }

        val bottom = row(55)

        key(bottom, "ABC", size = 16f) {
            open("letters")
        }

        key(bottom, "-") {
            commit("-")
        }

        deleteKey(bottom)
        enterKey(bottom)
    }

    private fun emoji() {

        val emojis = listOf(
            "😀", "😂", "🤣", "🥰", "😍", "😎", "😭", "🥺",
            "❤️", "💜", "💙", "🔥", "✨", "💯", "💕", "🫶",
            "👍", "👎", "👏", "🙏", "🤝", "💪", "👌", "🤌",
            "😘", "🤔", "😏", "🤯", "🥳", "😴", "😅", "😇",
            "🌹", "🌸", "🐱", "🐶", "🍕", "🚀", "🎉", "🎁"
        )

        emojis.chunked(8).forEach { group ->

            val line = row(48)

            group.forEach { emoji ->

                key(
                    line,
                    emoji,
                    size = 23f
                ) {
                    commit(emoji)
                }
            }
        }

        val bottom = row()

        key(
            bottom,
            "ABC",
            weight = 2f,
            background = palette.accent
        ) {
            open("letters")
        }

        key(bottom, "Пробел", size = 15f) {
            commit(" ")
        }

        deleteKey(bottom)
    }

    private fun languages() {

        Languages.all
            .withIndex()
            .toList()
            .chunked(3)
            .forEach { group ->

                val line = row(44)

                group.forEach { item ->

                    key(
                        line,
                        item.value.name,
                        background =
                            if (item.index == languageIndex)
                                palette.accent
                            else
                                palette.key,
                        size = 14f
                    ) {

                        languageIndex = item.index
                        shifted = false
                        capsLock = false

                        save()
                        open("letters")
                    }
                }
            }

        backButton()
    }

    private fun themePicker() {

        themes.withIndex().toList().chunked(2).forEach { group ->

            val line = row(57)

            group.forEach { item ->

                val selected = item.index == themeIndex

                key(
                    line,
                    if (selected)
                        "✓  ${item.value.name}"
                    else
                        item.value.name,
                    background = item.value.accent,
                    size = 17f
                ) {

                    themeIndex = item.index

                    save()
                    render()

                }.setTextColor(Color.WHITE)
            }
        }

        backButton()
    }

    private fun settings() {

        val vibRow = row()

        key(
            vibRow,
            "Вибрация: ${if (vibration) "ВКЛ" else "ВЫКЛ"}",
            size = 16f
        ) {
            vibration = !vibration
            save()
            render()
        }

        val numbers = row()

        key(
            numbers,
            "Цифровой ряд: ${if (numberRow) "ВКЛ" else "ВЫКЛ"}",
            size = 16f
        ) {
            numberRow = !numberRow
            save()
            render()
        }

        val heightRow = row()

        key(heightRow, "−", size = 24f) {
            keyHeight = (keyHeight - 4).coerceAtLeast(38)
            save()
            render()
        }

        key(
            heightRow,
            "Высота: $keyHeight",
            weight = 3f,
            size = 16f
        ) {
            keyHeight = 50
            save()
            render()
        }

        key(heightRow, "+", size = 24f) {
            keyHeight = (keyHeight + 4).coerceAtMost(66)
            save()
            render()
        }

        val shortcuts = row()

        key(shortcuts, "🌐 Языки", size = 16f) {
            open("languages")
        }

        key(shortcuts, "🎨 Темы", size = 16f) {
            open("themes")
        }

        backButton()
    }

    private fun backButton() {

        key(
            row(),
            "← Вернуться к клавиатуре",
            background = palette.accent,
            size = 16f
        ) {
            open("letters")
        }
    }

    private fun paste() {

        val clipboard = getSystemService(
            ClipboardManager::class.java
        )

        val clip = clipboard?.primaryClip ?: return

        if (clip.itemCount == 0) return

        val text = clip.getItemAt(0).text ?: return

        commit(text.toString())
    }

    override fun onFinishInputView(finishingInput: Boolean) {
        stopDelete()
        super.onFinishInputView(finishingInput)
    }

    override fun onDestroy() {
        stopDelete()
        handler.removeCallbacksAndMessages(null)
        super.onDestroy()
    }
}
```
