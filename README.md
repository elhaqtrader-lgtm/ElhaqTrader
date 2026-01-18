# ElhaqTrader
Android trading app Elhaq Trader – manual signal
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.elhaqtrader">

    <application
        android:allowBackup="true"
        android:label="Elhaq Trader"
        android:supportsRtl="true"
        android:theme="@style/Theme.AppCompat.Light.NoActionBar">
        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>
        </activity>
    </application>

</manifest>
apply plugin: 'com.android.application'

android {
    compileSdkVersion 33
    defaultConfig {
        applicationId "com.elhaqtrader"
        minSdkVersion 21
        targetSdkVersion 33
        versionCode 1
        versionName "1.0"
    }
    buildTypes {
        release {
            minifyEnabled false
        }
    }
}

dependencies {
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'androidx.recyclerview:recyclerview:1.3.0'
    implementation 'com.github.PhilJay:MPAndroidChart:v3.1.0'
}
package com.elhaqtrader;

import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.TextView;

import androidx.appcompat.app.AppCompatActivity;
import androidx.recyclerview.widget.LinearLayoutManager;
import androidx.recyclerview.widget.RecyclerView;

public class MainActivity extends AppCompatActivity {

    private TextView tvModal, tvProfit, tvLotRisk;
    private RecyclerView rvJournal;
    private Button btnInputSinyal;
    private JournalManager journalManager;

    private double modal = 300000;  // mulai modal

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        tvModal = findViewById(R.id.tvModal);
        tvProfit = findViewById(R.id.tvProfit);
        tvLotRisk = findViewById(R.id.tvLotRisk);
        rvJournal = findViewById(R.id.rvJournal);
        btnInputSinyal = findViewById(R.id.btnInputSinyal);

        journalManager = new JournalManager();

        rvJournal.setLayoutManager(new LinearLayoutManager(this));

        updateDashboard();

        btnInputSinyal.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                // nanti nanti bisa tambah dialog input sinyal manual
            }
        });
    }

    private void updateDashboard() {
        tvModal.setText("Modal: " + modal + " IDR");
        tvProfit.setText("Profit Hari Ini: 0 IDR");
        tvLotRisk.setText("Lot Rekomendasi: 0.01 | Risk: 2%");
    }
}
package com.elhaqtrader;

public class TradeManager {

    public static double calculateLot(double modal, double riskPercent,
                                      double slPips, double pipValue) {
        double riskAmount = modal * (riskPercent / 100);
        double lot = riskAmount / (slPips * pipValue);
        return Math.max(lot, 0.01);
    }
}
package com.elhaqtrader;

import java.util.ArrayList;
import java.util.List;

public class JournalManager {

    public static class Trade {
        public String pair;
        public double lot;
        public double entry;
        public double sl;
        public double tp;
        public double profit;
        public String status;
    }

    private List<Trade> journal = new ArrayList<>();

    public void addTrade(Trade trade) {
        journal.add(trade);
    }

    public List<Trade> getJournal() {
        return journal;
    }
}
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:padding="16dp"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#FFFFFF">

    <TextView
        android:id="@+id/tvModal"
        android:text="Modal: 0"
        android:textSize="18sp"
        android:textColor="#000000"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>

    <TextView
        android:id="@+id/tvProfit"
        android:text="Profit: 0"
        android:textSize="16sp"
        android:textColor="#008000"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>

    <TextView
        android:id="@+id/tvLotRisk"
        android:text="Lot: 0.01"
        android:textSize="16sp"
        android:textColor="#000000"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>

    <Button
        android:id="@+id/btnInputSinyal"
        android:text="Input Sinyal Manual"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>

    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/rvJournal"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"/>
</LinearLayout>
<resources>
    <color name="black">#000000</color>
    <color name="white">#FFFFFF</color>
    <color name="green">#008000</color>
</resources>
<resources>
    <color name="black">#000000</color>
    <color name="white">#FFFFFF</color>
    <color name="green">#008000</color>
</resources>
<resources>
    <string name="app_name">Elhaq Trader</string>
</resources>
