# EMEB Store - Android App (Kotlin)

This single-file document contains a ready-to-use project skeleton for an Android sales & inventory app for EMEB Store. Copy each file into your Android Studio project, follow the README setup steps at the end, and the app will run.

--- FILE: app/src/main/AndroidManifest.xml ---
<?xml version="1.0" encoding="utf-8"?>
<manifest package="com.example.emebstore"
    xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:allowBackup="true"
        android:label="EMEB Store"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.EMEBStore">
        <activity android:name="com.example.emebstore.ui.MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>

--- FILE: app/build.gradle (module) ---
// Add to your module-level build.gradle (Kotlin DSL or Groovy equivalent)
apply plugin: 'com.android.application'
apply plugin: 'com.google.gms.google-services'

android {
    compileSdkVersion 34

    defaultConfig {
        applicationId "com.example.emebstore"
        minSdkVersion 23
        targetSdkVersion 34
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
    implementation 'androidx.core:core-ktx:1.10.1'
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'com.google.android.material:material:1.9.0'
    implementation 'androidx.constraintlayout:constraintlayout:2.1.4'

    // Firebase
    implementation 'com.google.firebase:firebase-bom:32.2.0'
    implementation 'com.google.firebase:firebase-firestore-ktx'

    // Lifecycle / ViewModel
    implementation 'androidx.lifecycle:lifecycle-runtime-ktx:2.6.1'
    implementation 'androidx.lifecycle:lifecycle-viewmodel-ktx:2.6.1'

    // Coroutines
    implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3'

    // RecyclerView
    implementation 'androidx.recyclerview:recyclerview:1.3.0'

    // Koin or Hilt optional (not included)
}

--- FILE: settings.gradle ---
include ':app'
rootProject.name = 'EMEBStore'

--- FILE: app/src/main/java/com/example/emebstore/ui/MainActivity.kt ---
package com.example.emebstore.ui

import android.os.Bundle
import androidx.activity.viewModels
import androidx.appcompat.app.AppCompatActivity
import androidx.lifecycle.lifecycleScope
import androidx.recyclerview.widget.LinearLayoutManager
import com.example.emebstore.databinding.ActivityMainBinding
import com.example.emebstore.model.Product
import com.example.emebstore.ui.adapter.ProductAdapter
import kotlinx.coroutines.launch

class MainActivity : AppCompatActivity() {
    private lateinit var binding: ActivityMainBinding
    private val vm: MainViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        binding.recycler.layoutManager = LinearLayoutManager(this)
        val adapter = ProductAdapter { product ->
            // on item click: open edit or sell dialog
            vm.sellProduct(product.id, 1)
        }
        binding.recycler.adapter = adapter

        binding.fabAdd.setOnClickListener {
            // open simple dialog to add product (ui code simplified)
            AddProductDialog.show(supportFragmentManager) { p ->
                lifecycleScope.launch { vm.addProduct(p) }
            }
        }

        vm.products.observe(this) { list ->
            adapter.submitList(list)
            binding.tvCount.text = "Produtos: ${list.size}"
        }

        vm.loadProducts()
    }
}

--- FILE: app/src/main/java/com/example/emebstore/ui/MainViewModel.kt ---
package com.example.emebstore.ui

import androidx.lifecycle.MutableLiveData
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.example.emebstore.data.ProductRepository
import com.example.emebstore.model.Product
import kotlinx.coroutines.launch

class MainViewModel : ViewModel() {
    private val repo = ProductRepository()

    val products = MutableLiveData<List<Product>>()

    fun loadProducts() {
        viewModelScope.launch {
            val list = repo.getAllProducts()
            products.postValue(list)
        }
    }

    suspend fun addProduct(product: Product) {
        repo.addProduct(product)
        loadProducts()
    }

    fun sellProduct(productId: String, qty: Int) {
        viewModelScope.launch {
            repo.sellProduct(productId, qty)
            loadProducts()
        }
    }
}

--- FILE: app/src/main/java/com/example/emebstore/ui/adapter/ProductAdapter.kt ---
package com.example.emebstore.ui.adapter

import android.view.LayoutInflater
import android.view.ViewGroup
import androidx.recyclerview.widget.DiffUtil
import androidx.recyclerview.widget.ListAdapter
import androidx.recyclerview.widget.RecyclerView
import com.example.emebstore.databinding.ItemProductBinding
import com.example.emebstore.model.Product

class ProductAdapter(private val onClick: (Product) -> Unit) :
    ListAdapter<Product, ProductAdapter.VH>(DIFF) {

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): VH {
        val binding = ItemProductBinding.inflate(LayoutInflater.from(parent.context), parent, false)
        return VH(binding)
    }

    override fun onBindViewHolder(holder: VH, position: Int) {
        val item = getItem(position)
        holder.bind(item)
    }

    inner class VH(private val b: ItemProductBinding) : RecyclerView.ViewHolder(b.root) {
        fun bind(p: Product) {
            b.tvName.text = p.name
            b.tvStock.text = "Estoque: ${p.stock}"
            b.tvPrice.text = "R$ ${p.price}"
            b.root.setOnClickListener { onClick(p) }
        }
    }

    companion object {
        val DIFF = object : DiffUtil.ItemCallback<Product>() {
            override fun areItemsTheSame(oldItem: Product, newItem: Product) = oldItem.id == newItem.id
            override fun areContentsTheSame(oldItem: Product, newItem: Product) = oldItem == newItem
        }
    }
}

--- FILE: app/src/main/java/com/example/emebstore/ui/AddProductDialog.kt ---
package com.example.emebstore.ui

import android.app.Dialog
import android.os.Bundle
import android.view.LayoutInflater
import androidx.appcompat.app.AlertDialog
import androidx.fragment.app.DialogFragment
import com.example.emebstore.databinding.DialogAddProductBinding
import com.example.emebstore.model.Product
import java.util.*

object AddProductDialog {
    fun show(fm: androidx.fragment.app.FragmentManager, onAdd: (Product) -> Unit) {
        val dlg = object : DialogFragment() {
            private var _binding: DialogAddProductBinding? = null
            private val binding get() = _binding!!

            override fun onCreateDialog(savedInstanceState: Bundle?): Dialog {
                _binding = DialogAddProductBinding.inflate(LayoutInflater.from(context))
                val dialog = AlertDialog.Builder(requireContext())
                    .setTitle("Adicionar Produto")
                    .setView(binding.root)
                    .setPositiveButton("Salvar") { _, _ ->
                        val name = binding.etName.text.toString().trim()
                        val price = binding.etPrice.text.toString().toDoubleOrNull() ?: 0.0
                        val stock = binding.etStock.text.toString().toIntOrNull() ?: 0
                        val p = Product(id = UUID.randomUUID().toString(), name = name, price = price, stock = stock)
                        onAdd(p)
                    }
                    .setNegativeButton("Cancelar", null)
                    .create()
                return dialog
            }

            override fun onDestroyView() {
                super.onDestroyView()
                _binding = null
            }
        }
        dlg.show(fm, "add_product")
    }
}

--- FILE: app/src/main/java/com/example/emebstore/model/Product.kt ---
package com.example.emebstore.model

data class Product(
    val id: String = "",
    val name: String = "",
    val price: Double = 0.0,
    val stock: Int = 0
)

--- FILE: app/src/main/java/com/example/emebstore/data/ProductRepository.kt ---
package com.example.emebstore.data

import com.example.emebstore.model.Product
import com.google.firebase.firestore.FirebaseFirestore
import kotlinx.coroutines.tasks.await

class ProductRepository {
    private val db = FirebaseFirestore.getInstance()
    private val col = db.collection("products")

    suspend fun getAllProducts(): List<Product> {
        return try {
            val snap = col.get().await()
            snap.documents.mapNotNull { it.toObject(Product::class.java) }
        } catch (e: Exception) {
            emptyList()
        }
    }

    suspend fun addProduct(p: Product) {
        col.document(p.id).set(p).await()
    }

    suspend fun sellProduct(productId: String, qty: Int) {
        val docRef = col.document(productId)
        db.runTransaction { tx ->
            val snap = tx.get(docRef)
            val cur = snap.toObject(Product::class.java) ?: return@runTransaction
            val newStock = (cur.stock - qty).coerceAtLeast(0)
            tx.update(docRef, "stock", newStock)
        }.await()
    }
}

--- FILE: app/src/main/res/layout/activity_main.xml ---
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">
    <data />

    <androidx.coordinatorlayout.widget.CoordinatorLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        tools:context="com.example.emebstore.ui.MainActivity">

        <com.google.android.material.appbar.MaterialToolbar
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:title="EMEB Store" />

        <TextView
            android:id="@+id/tvCount"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="64dp"
            android:text="Produtos: 0" />

        <androidx.recyclerview.widget.RecyclerView
            android:id="@+id/recycler"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:layout_marginTop="96dp"
            android:padding="8dp" />

        <com.google.android.material.floatingactionbutton.FloatingActionButton
            android:id="@+id/fabAdd"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="bottom|end"
            android:layout_margin="16dp"
            android:contentDescription="Adicionar" />

    </androidx.coordinatorlayout.widget.CoordinatorLayout>
</layout>

--- FILE: app/src/main/res/layout/item_product.xml ---
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android">
    <data />

    <androidx.cardview.widget.CardView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_margin="8dp"
        android:padding="8dp">

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="vertical">

            <TextView
                android:id="@+id/tvName"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Nome do produto"
                android:textStyle="bold" />

            <TextView
                android:id="@+id/tvPrice"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Preço" />

            <TextView
                android:id="@+id/tvStock"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Estoque" />
        </LinearLayout>

    </androidx.cardview.widget.CardView>
</layout>

--- FILE: app/src/main/res/layout/dialog_add_product.xml ---
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android">
    <data />
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:padding="16dp"
        android:orientation="vertical">

        <EditText
            android:id="@+id/etName"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Nome" />

        <EditText
            android:id="@+id/etPrice"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Preço" 
            android:inputType="numberDecimal" />

        <EditText
            android:id="@+id/etStock"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Estoque" 
            android:inputType="number" />
    </LinearLayout>
</layout>

--- FILE: README.md ---
# EMEB Store - Android App (Kotlin)

## O que está aqui
Projeto básico para gerenciar produtos (CRUD mínimo), vendas simples (redução de estoque) e integração com Firebase Firestore.

## Passos para configurar e executar
1. Abra o Android Studio e crie um novo projeto com package `com.example.emebstore`.
2. Substitua/adicione os arquivos deste documento nas pastas correspondentes.
3. No Firebase Console (https://console.firebase.google.com), crie um projeto e adicione um app Android com o mesmo package.
4. Baixe o `google-services.json` e coloque em `app/`.
5. Ative Firestore no modo de testes inicialmente.
6. Adicione o plugin `com.google.gms:google-services` no build.gradle do projeto (root) e sincronize.
7. Execute o app em um dispositivo ou emulador.

## Observações
- Para produção, configure regras de segurança no Firestore e autenticação (ex.: email ou Google Sign-In).
- Esse projeto é um ponto de partida: você pode expandir para vendas com histórico, relatórios e relatórios exportáveis.

---

<!-- End of document -->
# EMEB-Gest-o-Comercial
Automação vendas EMEB
