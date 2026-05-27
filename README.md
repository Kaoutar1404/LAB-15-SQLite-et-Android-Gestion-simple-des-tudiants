# ✅ TÂCHE 1 — Modèle métier : Etudiant
## Étape 1.1 — Projet
- Nom : app
- Company Domain : ma.fst.projet
- Langage : Java
- Min SDK : 24+
---
## Étape 1.2 — Classe Etudiant
```java
package projet.fst.ma.app.classes;
public class Etudiant {
    private int id;
    private String nom;
    private String prenom;
    public Etudiant(String nom, String prenom) {
        this.nom = nom;
        this.prenom = prenom;
    }
    public Etudiant() {}
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }
    public String getNom() { return nom; }
    public void setNom(String nom) { this.nom = nom; }
    public String getPrenom() { return prenom; }
    public void setPrenom(String prenom) { this.prenom = prenom; }
}

✔️ Vérification

* Classe simple Java
* Aucun import requis
* Compilation OK

⸻

✅ TÂCHE 2 — SQLiteOpenHelper + CRUD

⸻

Étape 2.1 — MySQLiteHelper

package projet.fst.ma.app.util;
import android.content.Context;
import android.database.sqlite.SQLiteDatabase;
import android.database.sqlite.SQLiteOpenHelper;
public class MySQLiteHelper extends SQLiteOpenHelper {
    private static final int DATABASE_VERSION = 1;
    private static final String DATABASE_NAME = "ecole";
    private static final String CREATE_TABLE =
            "CREATE TABLE etudiant(" +
                    "id INTEGER PRIMARY KEY AUTOINCREMENT," +
                    "nom TEXT," +
                    "prenom TEXT)";
    public MySQLiteHelper(Context context) {
        super(context, DATABASE_NAME, null, DATABASE_VERSION);
    }
    @Override
    public void onCreate(SQLiteDatabase db) {
        db.execSQL(CREATE_TABLE);
    }
    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        db.execSQL("DROP TABLE IF EXISTS etudiant");
        onCreate(db);
    }
}

⸻

Étape 2.2 — EtudiantService (CRUD)

package projet.fst.ma.app.service;
import android.content.*;
import android.database.Cursor;
import android.database.sqlite.SQLiteDatabase;
import android.util.Log;
import java.util.*;
import projet.fst.ma.app.classes.Etudiant;
import projet.fst.ma.app.util.MySQLiteHelper;
public class EtudiantService {
    private static final String TABLE = "etudiant";
    private final MySQLiteHelper helper;
    public EtudiantService(Context context) {
        helper = new MySQLiteHelper(context);
    }
    public void create(Etudiant e) {
        SQLiteDatabase db = helper.getWritableDatabase();
        ContentValues v = new ContentValues();
        v.put("nom", e.getNom());
        v.put("prenom", e.getPrenom());
        db.insert(TABLE, null, v);
        db.close();
    }
    public void update(Etudiant e) {
        SQLiteDatabase db = helper.getWritableDatabase();
        ContentValues v = new ContentValues();
        v.put("nom", e.getNom());
        v.put("prenom", e.getPrenom());
        db.update(TABLE, v, "id=?", new String[]{String.valueOf(e.getId())});
        db.close();
    }
    public Etudiant findById(int id) {
        SQLiteDatabase db = helper.getReadableDatabase();
        Cursor c = db.query(TABLE, null, "id=?", new String[]{String.valueOf(id)}, null, null, null);
        Etudiant e = null;
        if (c.moveToFirst()) {
            e = new Etudiant();
            e.setId(c.getInt(0));
            e.setNom(c.getString(1));
            e.setPrenom(c.getString(2));
        }
        c.close();
        db.close();
        return e;
    }
    public void delete(Etudiant e) {
        SQLiteDatabase db = helper.getWritableDatabase();
        db.delete(TABLE, "id=?", new String[]{String.valueOf(e.getId())});
        db.close();
    }
    public List<Etudiant> findAll() {
        List<Etudiant> list = new ArrayList<>();
        SQLiteDatabase db = helper.getReadableDatabase();
        Cursor c = db.rawQuery("SELECT * FROM etudiant", null);
        if (c.moveToFirst()) {
            do {
                Etudiant e = new Etudiant();
                e.setId(c.getInt(0));
                e.setNom(c.getString(1));
                e.setPrenom(c.getString(2));
                list.add(e);
            } while (c.moveToNext());
        }
        c.close();
        db.close();
        return list;
    }
}

⸻

✔️ Vérification

* Compilation OK
* CRUD fonctionnel
* Logcat prêt

⸻

✅ TÂCHE 3 — Test Logcat

MainActivity (test)

package projet.fst.ma.app;
import android.os.Bundle;
import android.util.Log;
import androidx.appcompat.app.AppCompatActivity;
import projet.fst.ma.app.classes.Etudiant;
import projet.fst.ma.app.service.EtudiantService;
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        EtudiantService es = new EtudiantService(this);
        es.create(new Etudiant("ALAMI", "ALI"));
        es.create(new Etudiant("RAMI", "AMAL"));
        es.create(new Etudiant("SAFI", "MHMED"));
        for (Etudiant e : es.findAll()) {
            Log.d("ETUDIANT", e.getId() + " " + e.getNom());
        }
        es.delete(es.findById(1));
        Log.d("AFTER DELETE", "----");
        for (Etudiant e : es.findAll()) {
            Log.d("ETUDIANT", e.getId() + " " + e.getNom());
        }
    }
}

⸻

✔️ Vérification

* Logcat affiché
* Insert → Select → Delete OK

⸻

✅ TÂCHE 4 — Interface CRUD

⸻

activity_main.xml

<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    <EditText
        android:id="@+id/nom"
        android:hint="Nom"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"/>
    <EditText
        android:id="@+id/prenom"
        android:hint="Prenom"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"/>
    <Button
        android:id="@+id/bn"
        android:text="Ajouter"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>
    <EditText
        android:id="@+id/id"
        android:hint="ID"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"/>
    <Button
        android:id="@+id/load"
        android:text="Chercher"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>
    <Button
        android:id="@+id/delete"
        android:text="Supprimer"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>
    <TextView
        android:id="@+id/res"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"/>
</LinearLayout>

⸻

MainActivity (UI CRUD)

package projet.fst.ma.app;
import android.os.Bundle;
import android.view.View;
import android.widget.*;
import androidx.appcompat.app.AppCompatActivity;
import projet.fst.ma.app.classes.Etudiant;
import projet.fst.ma.app.service.EtudiantService;
public class MainActivity extends AppCompatActivity {
    EditText nom, prenom, id;
    Button add, search, delete;
    TextView res;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        EtudiantService es = new EtudiantService(this);
        nom = findViewById(R.id.nom);
        prenom = findViewById(R.id.prenom);
        id = findViewById(R.id.id);
        add = findViewById(R.id.bn);
        search = findViewById(R.id.load);
        delete = findViewById(R.id.delete);
        res = findViewById(R.id.res);
        add.setOnClickListener(v -> {
            es.create(new Etudiant(nom.getText().toString(), prenom.getText().toString()));
            nom.setText("");
            prenom.setText("");
            Toast.makeText(this, "Ajout OK", Toast.LENGTH_SHORT).show();
        });
        search.setOnClickListener(v -> {
            Etudiant e = es.findById(Integer.parseInt(id.getText().toString()));
            if (e != null) res.setText(e.getNom() + " " + e.getPrenom());
            else res.setText("Introuvable");
        });
        delete.setOnClickListener(v -> {
            Etudiant e = es.findById(Integer.parseInt(id.getText().toString()));
            if (e != null) {
                es.delete(e);
                res.setText("Supprimé");
            }
        });
    }
}
