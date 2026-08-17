Welcome to the rel-gio wiki!
#!/usr/bin/env bash
set -euo pipefail

ROOT="RelogioAI_project_tmp"
ZIPNAME="RelogioAI.zip"

rm -rf "$ROOT"
mkdir -p "$ROOT/app/src/main/java/com/relogioai/app/ui"
mkdir -p "$ROOT/app/src/main/java/com/relogioai/app/ble"
mkdir -p "$ROOT/app/src/main/java/com/relogioai/app/notification"
mkdir -p "$ROOT/app/src/main/java/com/relogioai/app/db"
mkdir -p "$ROOT/app/src/main/java/com/relogioai/app/repository"
mkdir -p "$ROOT/app/src/main/java/com/relogioai/app/settings"
mkdir -p "$ROOT/app/src/main/java/com/relogioai/app/ai"
mkdir -p "$ROOT/app/src/main/java/com/relogioai/app/voice"
mkdir -p "$ROOT/app/src/main/java/com/relogioai/app/model"
mkdir -p "$ROOT/app/src/main/res/layout"
mkdir -p "$ROOT/app/src/main/res/values"

cat > "$ROOT/settings.gradle" <<'EOF'
rootProject.name = "RelogioAI"
include ':app'
EOF

cat > "$ROOT/build.gradle" <<'EOF'
buildscript {
    repositories {
        google()
        mavenCentral()
    }
    dependencies {
        classpath "com.android.tools.build:gradle:8.1.0"
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:1.8.10"
    }
}

allprojects {
    repositories {
        google()
        mavenCentral()
    }
}
EOF

cat > "$ROOT/app/build.gradle" <<'EOF'
plugins {
    id 'com.android.application'
    id 'kotlin-android'
    id 'kotlin-kapt'
}

android {
    namespace 'com.relogioai.app'
    compileSdk 34

    defaultConfig {
        applicationId "com.relogioai.app"
        minSdk 24
        targetSdk 34
        versionCode 1
        versionName "0.1"
    }

    buildTypes {
        release {
            isMinifyEnabled = false
        }
    }

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_17
        targetCompatibility JavaVersion.VERSION_17
    }
    kotlinOptions {
        jvmTarget = '17'
    }
}

dependencies {
    implementation "org.jetbrains.kotlin:kotlin-stdlib:1.8.10"
    implementation 'androidx.core:core-ktx:1.10.1'
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'com.google.android.material:material:1.9.0'
    implementation 'androidx.constraintlayout:constraintlayout:2.1.4'

    // Lifecycle / Coroutines
    implementation 'androidx.lifecycle:lifecycle-runtime-ktx:2.6.1'
    implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.1'

    // Room
    implementation "androidx.room:room-runtime:2.6.0"
    kapt "androidx.room:room-compiler:2.6.0"
    implementation "androidx.room:room-ktx:2.6.0"

    // Retrofit/OkHttp for optional OpenAI example
    implementation 'com.squareup.retrofit2:retrofit:2.9.0'
    implementation 'com.squareup.retrofit2:converter-moshi:2.9.0'
    implementation 'com.squareup.okhttp3:okhttp:4.11.0'
}
EOF

cat > "$ROOT/app/src/main/AndroidManifest.xml" <<'EOF'
<?xml version="1.0" encoding="utf-8"?>
<manifest package="com.relogioai.app" xmlns:android="http://schemas.android.com/apk/res/android">

  <!-- Permissões BLE modernas -->
  <uses-permission android:name="android.permission.BLUETOOTH" />
  <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
  <uses-permission android:name="android.permission.BLUETOOTH_SCAN" android:usesPermissionFlags="neverForLocation"/>
  <uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
  <uses-permission android:name="android.permission.BLUETOOTH_ADVERTISE" />
  <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>

  <!-- Microfone (se usar voz no celular) -->
  <uses-permission android:name="android.permission.RECORD_AUDIO" />

  <application
    android:allowBackup="true"
    android:label="@string/app_name"
    android:theme="@style/Theme.RelogioAI">
    <service
      android:name=".notification.ReLogioNotificationListener"
      android:label="RelogioAI Notification Listener"
      android:permission="android.permission.BIND_NOTIFICATION_LISTENER_SERVICE">
      <intent-filter>
        <action android:name="android.service.notification.NotificationListenerService" />
      </intent-filter>
    </service>

    <activity android:name=".ui.MainActivity">
      <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
      </intent-filter>
    </activity>
  </application>
</manifest>
EOF

cat > "$ROOT/app/src/main/java/com/relogioai/app/ui/MainActivity.kt" <<'EOF'
package com.relogioai.app.ui

import android.Manifest
import android.bluetooth.BluetoothAdapter
import android.bluetooth.BluetoothManager
import android.content.Intent
import android.os.Build
import android.os.Bundle
import android.provider.Settings
import android.widget.Button
import android.widget.TextView
import androidx.activity.result.contract.ActivityResultContracts
import androidx.appcompat.app.AppCompatActivity
import com.relogioai.app.R
import com.relogioai.app.ble.BleScanner

class MainActivity : AppCompatActivity() {

    private lateinit var bleScanner: BleScanner
    private lateinit var statusTv: TextView
    private lateinit var btnScan: Button

    private val requestPermissions = registerForActivityResult(
        ActivityResultContracts.RequestMultiplePermissions()
    ) { perms ->
        // start scan se as permissões necessárias concedidas
        bleScanner.startScan()
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        statusTv = findViewById(R.id.statusText)
        btnScan = findViewById(R.id.btnScan)

        val btManager = getSystemService(BLUETOOTH_SERVICE) as BluetoothManager
        val btAdapter = btManager.adapter
        if (btAdapter == null || !btAdapter.isEnabled) {
            startActivity(Intent(BluetoothAdapter.ACTION_REQUEST_ENABLE))
        }

        bleScanner = BleScanner(this) { address, name, rssi ->
            runOnUiThread {
                statusTv.text = "Encontrado: ${name ?: "desconhecido"} ($address) rssi=$rssi"
            }
            // você pode abrir detalhe / conectar usando BleConnection
        }

        btnScan.setOnClickListener {
            requestNeededPermissions()
        }
    }

    private fun requestNeededPermissions() {
        val perms = mutableListOf<String>()
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
            perms.add(Manifest.permission.BLUETOOTH_SCAN)
            perms.add(Manifest.permission.BLUETOOTH_CONNECT)
        } else {
            perms.add(Manifest.permission.ACCESS_FINE_LOCATION)
        }
        // microfone (se precisar)
        perms.add(Manifest.permission.RECORD_AUDIO)
        requestPermissions.launch(perms.toTypedArray())
    }

    override fun onStart() {
        super.onStart()
        // checar se Notification Listener ativo, caso contrário, sugerir ao usuário
        val enabled = Settings.Secure.getString(contentResolver, "enabled_notification_listeners")
        if (enabled == null || !enabled.contains(packageName)) {
            // sugerir abrir as configurações (não forçar)
        }
    }
}
EOF

cat > "$ROOT/app/src/main/java/com/relogioai/app/ble/BleScanner.kt" <<'EOF'
package com.relogioai.app.ble

import android.annotation.SuppressLint
import android.bluetooth.BluetoothAdapter
import android.bluetooth.BluetoothDevice
import android.bluetooth.le.*
import android.content.Context
import android.util.Log

class BleScanner(
    private val context: Context,
    private val onDeviceFound: (address: String, name: String?, rssi: Int) -> Unit
) {
    private val bluetoothAdapter: BluetoothAdapter? =
        (context.getSystemService(Context.BLUETOOTH_SERVICE) as? android.bluetooth.BluetoothManager)?.adapter
    private val scanner: BluetoothLeScanner? = bluetoothAdapter?.bluetoothLeScanner

    private val scanCallback = object : ScanCallback() {
        override fun onScanResult(callbackType: Int, result: ScanResult) {
            super.onScanResult(callbackType, result)
            val device: BluetoothDevice = result.device
            val rssi = result.rssi
            Log.i("BleScanner", "Found ${device.address} name=${device.name} rssi=$rssi")
            onDeviceFound(device.address, device.name, rssi)
        }

        override fun onBatchScanResults(results: MutableList<ScanResult>) {
            results.forEach { onScanResult(ScanSettings.CALLBACK_TYPE_ALL_MATCHES, it) }
        }

        override fun onScanFailed(errorCode: Int) {
            Log.e("BleScanner", "Scan failed: $errorCode")
        }
    }

    @SuppressLint("MissingPermission")
    fun startScan() {
        try {
            val settings = ScanSettings.Builder()
                .setScanMode(ScanSettings.SCAN_MODE_LOW_LATENCY)
                .build()
            val filters = listOf<ScanFilter>()
            scanner?.startScan(filters, settings, scanCallback)
            Log.i("BleScanner", "Scan started")
        } catch (e: Exception) {
            Log.e("BleScanner", "startScan error: ${e.message}")
        }
    }

    @SuppressLint("MissingPermission")
    fun stopScan() {
        try {
            scanner?.stopScan(scanCallback)
            Log.i("BleScanner", "Scan stopped")
        } catch (e: Exception) {
            Log.e("BleScanner", "stopScan error: ${e.message}")
        }
    }
}
EOF

cat > "$ROOT/app/src/main/java/com/relogioai/app/ble/BleConnection.kt" <<'EOF'
package com.relogioai.app.ble

import android.annotation.SuppressLint
import android.bluetooth.*
import android.content.Context
import android.util.Log
import java.util.*

class BleConnection(private val context: Context, private val device: BluetoothDevice) {
    private var gatt: BluetoothGatt? = null

    fun connect(autoConnect: Boolean = false) {
        gatt = device.connectGatt(context, autoConnect, gattCallback)
    }

    fun disconnect() {
        try {
            gatt?.disconnect()
            gatt?.close()
            gatt = null
        } catch (e: Exception) {
            Log.e("BleConnection", "disconnect error: ${e.message}")
        }
    }

    private val gattCallback = object : BluetoothGattCallback() {
        override fun onConnectionStateChange(g: BluetoothGatt, status: Int, newState: Int) {
            super.onConnectionStateChange(g, status, newState)
            if (newState == BluetoothProfile.STATE_CONNECTED) {
                Log.i("BleConnection", "Connected, discovering services...")
                g.discoverServices()
            } else if (newState == BluetoothProfile.STATE_DISCONNECTED) {
                Log.i("BleConnection", "Disconnected")
            }
        }

        override fun onServicesDiscovered(g: BluetoothGatt, status: Int) {
            super.onServicesDiscovered(g, status)
            val services = g.services
            services.forEach { service ->
                Log.i("BleConnection", "Service ${service.uuid}")
                service.characteristics.forEach { c ->
                    Log.i("BleConnection", "  Char ${c.uuid} props=${c.properties}")
                }
            }
        }

        override fun onCharacteristicRead(g: BluetoothGatt, characteristic: BluetoothGattCharacteristic, status: Int) {
            if (status == BluetoothGatt.GATT_SUCCESS) {
                val value = characteristic.value
                Log.i("BleConnection", "Read ${characteristic.uuid} = ${value?.size ?: 0} bytes")
            }
        }

        override fun onCharacteristicChanged(g: BluetoothGatt, characteristic: BluetoothGattCharacteristic) {
            val value = characteristic.value
            Log.i("BleConnection", "Notify ${characteristic.uuid} bytes=${value?.size ?: 0}")
        }
    }

    fun characteristicPropertiesToSet(props: Int): Set<String> {
        val set = mutableSetOf<String>()
        if (props and BluetoothGattCharacteristic.PROPERTY_READ != 0) set.add("READ")
        if (props and BluetoothGattCharacteristic.PROPERTY_WRITE != 0) set.add("WRITE")
        if (props and BluetoothGattCharacteristic.PROPERTY_WRITE_NO_RESPONSE != 0) set.add("WRITE_NO_RESPONSE")
        if (props and BluetoothGattCharacteristic.PROPERTY_NOTIFY != 0) set.add("NOTIFY")
        if (props and BluetoothGattCharacteristic.PROPERTY_INDICATE != 0) set.add("INDICATE")
        return set
    }

    @SuppressLint("MissingPermission")
    fun enableNotifications(characteristic: BluetoothGattCharacteristic): Boolean {
        gatt ?: return false
        val res = gatt!!.setCharacteristicNotification(characteristic, true)
        val cccdUuid = UUID.fromString("00002902-0000-1000-8000-00805f9b34fb")
        val cccd = characteristic.getDescriptor(cccdUuid)
        if (cccd != null) {
            cccd.value = BluetoothGattDescriptor.ENABLE_NOTIFICATION_VALUE
            return gatt!!.writeDescriptor(cccd)
        }
        return res
    }
}
EOF

cat > "$ROOT/app/src/main/java/com/relogioai/app/notification/ReLogioNotificationListener.kt" <<'EOF'
package com.relogioai.app.notification

import android.app.PendingIntent
import android.service.notification.NotificationListenerService
import android.service.notification.StatusBarNotification
import android.util.Log
import androidx.core.app.NotificationCompat
import androidx.core.app.RemoteInput

class ReLogioNotificationListener : NotificationListenerService() {
    override fun onNotificationPosted(sbn: StatusBarNotification) {
        val pkg = sbn.packageName
        val notif = sbn.notification
        val extras = notif.extras
        val title = extras.getString("android.title")
        val text = extras.getCharSequence("android.text")?.toString()
        Log.i("NotifListener", "Pkg=$pkg Title=$title Text=$text")

        val actions = notif.actions
        actions?.forEach { action ->
            val remoteInputs = action.remoteInputs
            if (!remoteInputs.isNullOrEmpty()) {
                Log.i("NotifListener", "Found reply Action for pkg=$pkg")
                // armazenar para uso posterior
            }
        }
    }

    override fun onNotificationRemoved(sbn: StatusBarNotification) {
    }

    private fun trySendReply(pendingIntent: PendingIntent, inputKey: String, text: String) {
        try {
            val intent = android.content.Intent()
            val bundle = android.os.Bundle()
            bundle.putCharSequence(inputKey, text)
            RemoteInput.addResultsToIntent(
                arrayOf(RemoteInput.Builder(inputKey).build()), intent, bundle
            )
            pendingIntent.send(this, 0, intent)
        } catch (e: Exception) {
            Log.e("NotifListener", "reply failed: ${e.message}")
        }
    }
}
EOF

cat > "$ROOT/app/src/main/java/com/relogioai/app/db/Entities.kt" <<'EOF'
package com.relogioai.app.db

import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity
data class KnownDevice(
    @PrimaryKey val address: String,
    val name: String?,
    val lastSeen: Long
)

@Entity
data class BleServiceEntity(
    @PrimaryKey val id: String,
    val deviceAddress: String,
    val uuid: String
)

@Entity
data class BleCharacteristicEntity(
    @PrimaryKey val id: String,
    val deviceAddress: String,
    val serviceUuid: String,
    val charUuid: String,
    val properties: Int
)
EOF

cat > "$ROOT/app/src/main/java/com/relogioai/app/db/Daos.kt" <<'EOF'
package com.relogioai.app.db

import androidx.room.Dao
import androidx.room.Insert
import androidx.room.OnConflictStrategy
import androidx.room.Query

@Dao
interface DeviceDao {
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertDevice(device: KnownDevice)

    @Query("SELECT * FROM KnownDevice WHERE address = :address LIMIT 1")
    suspend fun getDevice(address: String): KnownDevice?
}

@Dao
interface ServiceDao {
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertService(service: BleServiceEntity)
}

@Dao
interface CharacteristicDao {
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertChar(c: BleCharacteristicEntity)
}
EOF

cat > "$ROOT/app/src/main/java/com/relogioai/app/db/AppDatabase.kt" <<'EOF'
package com.relogioai.app.db

import android.content.Context
import androidx.room.Database
import androidx.room.Room
import androidx.room.RoomDatabase

@Database(
    entities = [KnownDevice::class, BleServiceEntity::class, BleCharacteristicEntity::class],
    version = 1,
    exportSchema = false
)
abstract class AppDatabase : RoomDatabase() {
    abstract fun deviceDao(): DeviceDao
    abstract fun serviceDao(): ServiceDao
    abstract fun charDao(): CharacteristicDao

    companion object {
        @Volatile
        private var INSTANCE: AppDatabase? = null

        fun get(context: Context): AppDatabase {
            return INSTANCE ?: synchronized(this) {
                val instance = Room.databaseBuilder(
                    context.applicationContext,
                    AppDatabase::class.java,
                    "relogioai_db"
                ).build()
                INSTANCE = instance
                instance
            }
        }
    }
}
EOF

cat > "$ROOT/app/src/main/java/com/relogioai/app/repository/DeviceRepository.kt" <<'EOF'
package com.relogioai.app.repository

import android.content.Context
import com.relogioai.app.db.AppDatabase
import com.relogioai.app.db.BleCharacteristicEntity
import com.relogioai.app.db.BleServiceEntity
import com.relogioai.app.db.KnownDevice

class DeviceRepository(context: Context) {
    private val db = AppDatabase.get(context)
    private val deviceDao = db.deviceDao()
    private val serviceDao = db.serviceDao()
    private val charDao = db.charDao()

    suspend fun saveDevice(address: String, name: String, lastSeen: Long) {
        deviceDao.insertDevice(KnownDevice(address, name, lastSeen))
    }

    suspend fun saveService(deviceAddress: String, uuid: String) {
        val id = "$deviceAddress|$uuid"
        serviceDao.insertService(BleServiceEntity(id, deviceAddress, uuid))
    }

    suspend fun saveCharacteristic(deviceAddress: String, serviceUuid: String, charUuid: String, properties: Int) {
        val id = "$deviceAddress|$serviceUuid|$charUuid"
        charDao.insertChar(BleCharacteristicEntity(id, deviceAddress, serviceUuid, charUuid, properties))
    }
}
EOF

cat > "$ROOT/app/src/main/java/com/relogioai/app/settings/SettingsManager.kt" <<'EOF'
package com.relogioai.app.settings

import android.content.Context
import androidx.preference.PreferenceManager

class SettingsManager(private val context: Context) {
    private val prefs = PreferenceManager.getDefaultSharedPreferences(context)

    var autoReplyEnabled: Boolean
        get() = prefs.getBoolean("auto_reply", false)
        set(value) = prefs.edit().putBoolean("auto_reply", value).apply()
}
EOF

cat > "$ROOT/app/src/main/java/com/relogioai/app/ai/AIReplyEngine.kt" <<'EOF'
package com.relogioai.app.ai

interface AIReplyEngine {
    data class Options(
        val style: String = "normal", // curta, detalhada, formal, casual, etc
        val personalized: Boolean = false
    )

    suspend fun generateReply(contextMessages: List<String>, options: Options): String
}
EOF

cat > "$ROOT/app/src/main/java/com/relogioai/app/ai/OpenAiClient.kt" <<'EOF'
package com.relogioai.app.ai

import com.squareup.moshi.Json
import com.squareup.moshi.JsonClass
import retrofit2.Call
import retrofit2.http.Body
import retrofit2.http.Header
import retrofit2.http.Headers
import retrofit2.http.POST

// NOTE: This is an example Retrofit interface for OpenAI. You must provide your API key
// securely and never commit it to source control. The project README explains how.
interface OpenAiService {
    @POST("v1/chat/completions")
    fun createChatCompletion(
        @Header("Authorization") authorization: String,
        @Body body: ChatRequest
    ): Call<ChatResponse>
}

@JsonClass(generateAdapter = true)
data class ChatRequest(
    val model: String,
    val messages: List<ChatMessage>,
    val max_tokens: Int = 150
)

@JsonClass(generateAdapter = true)
data class ChatMessage(
    val role: String,
    val content: String
)

@JsonClass(generateAdapter = true)
data class ChatResponse(
    @Json(name = "id") val id: String,
    @Json(name = "choices") val choices: List<Choice>
) {
    @JsonClass(generateAdapter = true)
    data class Choice(
        val index: Int,
        val message: ChatMessage
    )
}
EOF

cat > "$ROOT/app/src/main/java/com/relogioai/app/ai/AIReplyEngineOpenAI.kt" <<'EOF'
package com.relogioai.app.ai

import android.util.Log
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import retrofit2.Retrofit
import retrofit2.converter.moshi.MoshiConverterFactory
import retrofit2.awaitResponse

class AIReplyEngineOpenAI(private val apiKey: String?) : AIReplyEngine {
    private val service by lazy {
        Retrofit.Builder()
            .baseUrl("https://api.openai.com/")
            .addConverterFactory(MoshiConverterFactory.create())
            .build()
            .create(OpenAiService::class.java)
    }

    override suspend fun generateReply(contextMessages: List<String>, options: AIReplyEngine.Options): String {
        if (apiKey.isNullOrBlank()) {
            return "Erro: OpenAI API key não configurada."
        }
        return withContext(Dispatchers.IO) {
            try {
                val msgs = contextMessages.map { ChatMessage(role = "user", content = it) }
                val req = ChatRequest(model = "gpt-3.5-turbo", messages = msgs)
                val call = service.createChatCompletion("Bearer $apiKey", req)
                val resp = call.awaitResponse()
                if (resp.isSuccessful) {
                    val body = resp.body()
                    val choice = body?.choices?.firstOrNull()
                    choice?.message?.content ?: "Sem resposta."
                } else {
                    Log.e("AIReply", "OpenAI error: ${resp.code()} ${resp.errorBody()?.string()}")
                    "Erro na API: ${resp.code()}"
                }
            } catch (e: Exception) {
                Log.e("AIReply", "Exception: ${e.message}")
                "Erro interno: ${e.message}"
            }
        }
    }
}
EOF

cat > "$ROOT/app/src/main/java/com/relogioai/app/voice/VoiceManager.kt" <<'EOF'
package com.relogioai.app.voice

import android.content.Context

interface VoiceManager {
    fun startListening(context: Context, onResult: (text: String) -> Unit, onError: (Throwable) -> Unit)
    fun stopListening()
}
EOF

cat > "$ROOT/app/src/main/java/com/relogioai/app/model/WatchCapabilities.kt" <<'EOF'
package com.relogioai.app.model

data class WatchCapabilities(
    var bluetoothClassic: Boolean? = null,
    var bluetoothLE: Boolean? = null,
    var batteryExposed: Boolean? = null,
    var notificationsSupported: Boolean? = null,
    var replySupported: Boolean? = null,
    var microphone: String? = null,
    var heartRate: Boolean? = null,
    var steps: Boolean? = null,
    var gps: Boolean? = null,
    var nfc: Boolean? = null
)
EOF

cat > "$ROOT/app/src/main/res/layout/activity_main.xml" <<'EOF'
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas*
