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

        button("2. Выбрать Luma Keyboard") {
            getSystemService(InputMethodManager::class.java)
                ?.showInputMethodPicker()
        }

        label("Попробуй клавиатуру здесь", 16f)

        root.addView(EditText(this).apply {
            hint = "Напиши что-нибудь..."
            setTextColor(Color.WHITE)
            setHintTextColor(Color.LTGRAY)
            isSaveEnabled = false
            minLines = 2
        })

        label("Настройки оформления — кнопка ⚙ на клавиатуре", 14f)
        label("Работает без интернета", 14f)

        setContentView(ScrollView(this).apply {
            isFillViewport = true
            addView(root)
        })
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

class LumaKeyboard : InputMethodService() {

    data class Palette(
        val name: String,
        val background: String,
        val key: String,
        val special: String,
        val pressed: String,
        val text: String
    )

    private val palettes = listOf(
        Palette(
            "Graphite", "#252525", "#666666",
            "#444444", "#929292", "#FFFFFF"
        ),
        Palette(
            "Black", "#101010", "#393939",
            "#252525", "#666666", "#FFFFFF"
        ),
        Palette(
            "Lavender", "#211E29", "#5C566A",
            "#403B4A", "#8C7AAD", "#FFFFFF"
        ),
        Palette(
            "Pink", "#33242B", "#805B6C",
            "#593D4A", "#AE8197", "#FFFFFF"
        ),
        Palette(
            "Light", "#D3D5DA", "#FFFFFF",
            "#AEB4BF", "#E7E7E7", "#202124"
        )
    )

    private lateinit var root: LinearLayout

    private val prefs by lazy {
        getSharedPreferences("luma_v2", MODE_PRIVATE)
    }

    private val handler = Handler(Looper.getMainLooper())

    private var deleting = false
    private var languageIndex = 0
    private var paletteIndex = 0
    private var keyHeight = 52
    private var numberRow = false
    private var vibration = true
    private var shifted = false
    private var capsLock = false
    private var lastShift = 0L
    private var page = "letters"

    private val palette: Palette
        get() = palettes[paletteIndex]

    private val language: KeyboardLanguage
        get() = Languages.all[languageIndex]

    private fun dp(value: Int): Int =
        (value * resources.displayMetrics.density).toInt()

    private fun color(value: String): Int =
        Color.parseColor(value)

    override fun onCreateInputView(): View {
        languageIndex = prefs.getInt("language", 0)
            .coerceIn(0, Languages.all.lastIndex)

        paletteIndex = prefs.getInt("palette", 0)
            .coerceIn(0, palettes.lastIndex)

        keyHeight = prefs.getInt("height", 52)
            .coerceIn(42, 68)

        numberRow = prefs.getBoolean("numbers", false)
        vibration = prefs.getBoolean("vibration", true)

        root = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            layoutDirection = View.LAYOUT_DIRECTION_LTR
            setPadding(dp(2), dp(3), dp(2), dp(5))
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
        lastShift = 0L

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

    override fun onEvaluateFullscreenMode(): Boolean = false

    private fun save() {
        prefs.edit()
            .putInt("language", languageIndex)
            .putInt("palette", paletteIndex)
            .putInt("height", keyHeight)
            .putBoolean("numbers", numberRow)
            .putBoolean("vibration", vibration)
            .apply()
    }

    private fun shape(hex: String): GradientDrawable {
        return GradientDrawable().apply {
            cornerRadius = dp(6).toFloat()
            setColor(color(hex))
        }
    }

    private fun keyBackground(hex: String): StateListDrawable {
        return StateListDrawable().apply {
            addState(
                intArrayOf(android.R.attr.state_pressed),
                shape(palette.pressed)
            )
            addState(intArrayOf(), shape(hex))
        }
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

    private fun key(
        line: LinearLayout,
        label: String,
        weight: Float = 1f,
        special: Boolean = false,
        size: Float = 21f,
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
                "sans-serif",
                Typeface.NORMAL
            )

            setTextColor(color(palette.text))

            background = keyBackground(
                if (special) palette.special else palette.key
            )

            setOnClickListener {
                vibrate()
                action()
            }
        }

        line.addView(
            button,
            LinearLayout.LayoutParams(
                0,
                LinearLayout.LayoutParams.MATCH_PARENT,
                weight
            ).apply {
                setMargins(dp(2), dp(4), dp(2), dp(4))
            }
        )

        return button
    }

    @Suppress("DEPRECATION")
    private fun vibrate() {
        if (!vibration) return

        val vibrator = getSystemService(Vibrator::class.java)

        if (vibrator?.hasVibrator() == true) {
            vibrator.vibrate(
                VibrationEffect.createOneShot(10, 50)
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
            "numeric" -> numeric()
            "emoji" -> emoji()
            "languages" -> languagePicker()
            "settings" -> settings()
            else -> letters()
        }
    }

    private fun open(target: String) {
        page = target
        render()
    }

    private fun toolbar() {
        val line = row(39)

        key(line, "ABC", special = true, size = 14f) {
            open("letters")
        }

        key(line, "🌐", special = true, size = 18f) {
            open("languages")
        }

        key(line, "📋", special = true, size = 18f) {
            paste()
        }

        key(line, "☺", special = true, size = 22f) {
            open("emoji")
        }

        key(line, "⚙", special = true, size = 21f) {
            open("settings")
        }
    }

    private fun letters() {
        if (numberRow) {
            val digits = row(38)

            "1234567890".forEach { digit ->
                key(digits, digit.toString(), size = 16f) {
                    commit(digit.toString())
                }
            }
        }

        language.rows.forEachIndexed { index, chars ->
            val line = row()
            val controlRow = index == language.rows.lastIndex

            if (controlRow) {
                key(
                    line,
                    if (capsLock) "⇪" else "⇧",
                    weight = 1.3f,
                    special = true,
                    size = 25f
                ) {
                    shift()
                }
            }

            chars.forEach { char ->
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
                    size = if (chars.length >= 12) 16f else 20f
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

    private fun bottomBar() {
        val line = row(keyHeight + 4)

        key(
            line,
            if (page == "symbols") "ABC" else "123",
            weight = 1.3f,
            special = true,
            size = 16f
        ) {
            open(if (page == "symbols") "letters" else "symbols")
        }

        val globe = key(
            line,
            "🌐",
            weight = 1.1f,
            special = true,
            size = 18f
        ) {
            languageIndex = (languageIndex + 1) % Languages.all.size
            shifted = false
            capsLock = false
            save()
            open("letters")
        }

        globe.setOnLongClickListener {
            open("languages")
            true
        }

        key(line, ",", weight = 0.7f, size = 20f) {
            commit(",")
        }

        key(line, language.name, weight = 4f, size = 14f) {
            commit(" ")
        }

        key(line, ".", weight = 0.7f, size = 20f) {
            commit(".")
        }

        enterKey(line)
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
            val deleted =
                connection.deleteSurroundingTextInCodePoints(1, 0)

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
            weight = 1.3f,
            special = true,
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
                    handler.postDelayed(repeatDelete, 400)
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
            weight = 1.4f,
            special = true,
            size = 22f
        ) {
            val noAction =
                (options and EditorInfo.IME_FLAG_NO_ENTER_ACTION) != 0

            if (
                !noAction &&
                action != EditorInfo.IME_ACTION_NONE &&
                action != EditorInfo.IME_ACTION_UNSPECIFIED
            ) {
                val handled =
                    currentInputConnection?.performEditorAction(action) == true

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

        val line = row(55)

        key(line, "ABC", special = true, size = 16f) {
            open("letters")
        }

        key(line, "-") {
            commit("-")
        }

        deleteKey(line)
        enterKey(line)
    }

    private fun emoji() {
        val items = listOf(
            "😀", "😂", "🤣", "🥰", "😍", "😎", "😭", "🥺",
            "❤️", "💜", "💙", "🔥", "✨", "💯", "💕", "🫶",
            "👍", "👎", "👏", "🙏", "🤝", "💪", "👌", "🤌",
            "😘", "🤔", "😏", "🤯", "🥳", "😴", "😅", "😇",
            "🌹", "🌸", "🐱", "🐶", "🍕", "🚀", "🎉", "🎁"
        )

        items.chunked(8).forEach { group ->
            val line = row(48)

            group.forEach { item ->
                key(line, item, size = 22f) {
                    commit(item)
                }
            }
        }

        val line = row()

        key(
            line,
            "ABC",
            weight = 2f,
            special = true,
            size = 16f
        ) {
            open("letters")
        }

        key(line, "Пробел", weight = 3f, size = 15f) {
            commit(" ")
        }

        deleteKey(line)
    }

    private fun languagePicker() {
        Languages.all.withIndex().toList().chunked(3).forEach { group ->
            val line = row(44)

            group.forEach { item ->
                val title =
                    if (item.index == languageIndex) "✓ ${item.value.name}"
                    else item.value.name

                key(line, title, special = true, size = 13f) {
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

    private fun settings() {
        val themeLine = row()

        key(
            themeLine,
            "Тема: ${palette.name}  ›",
            special = true,
            size = 16f
        ) {
            paletteIndex = (paletteIndex + 1) % palettes.size
            save()
            render()
        }

        val numbersLine = row()

        key(
            numbersLine,
            "Цифровой ряд: ${if (numberRow) "ВКЛ" else "ВЫКЛ"}",
            special = true,
            size = 16f
        ) {
            numberRow = !numberRow
            save()
            render()
        }

        val vibrationLine = row()

        key(
            vibrationLine,
            "Вибрация: ${if (vibration) "ВКЛ" else "ВЫКЛ"}",
            special = true,
            size = 16f
        ) {
            vibration = !vibration
            save()
            render()
        }

        val heightLine = row()

        key(heightLine, "−", special = true, size = 24f) {
            keyHeight = (keyHeight - 4).coerceAtLeast(42)
            save()
            render()
        }

        key(
            heightLine,
            "Высота: $keyHeight",
            weight = 3f,
            special = true,
            size = 16f
        ) {
            keyHeight = 52
            save()
            render()
        }

        key(heightLine, "+", special = true, size = 24f) {
            keyHeight = (keyHeight + 4).coerceAtMost(68)
            save()
            render()
        }

        val languageLine = row()

        key(
            languageLine,
            "🌐 Выбрать язык",
            special = true,
            size = 16f
        ) {
            open("languages")
        }

        backButton()
    }

    private fun backButton() {
        key(
            row(),
            "← Вернуться к клавиатуре",
            special = true,
            size = 16f
        ) {
            open("letters")
        }
    }

    private fun paste() {
        val clipboard = getSystemService(ClipboardManager::class.java)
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
