# Mi-Recetario-app.
-app/src/main/java/com/example/recetario/MainActivity.kt
package com.example.recetario

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.LazyRow
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

// 1. Modelo de Datos de la Receta
data class Receta(
    val titulo: String,
    val ingredientes: String,
    val preparacion: String,
    val momento: String, // Desayuno, Almuerzo, Cena
    val tipo: String     // Sopa, Ensalada, Postre, Principal
)

class MainActivity : ComponentActivity() {
    override class onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    PantallaRecetario()
                }
            }
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun PantallaRecetario() {
    // 2. Base de datos Offline (Puedes añadir más recetas aquí siguiendo el formato)
    val listaRecetas = remember {
        listOf(
            Receta("Avena con Frutas", "Avena, Leche, Plátano, Fresas", "Cocinar la avena con leche y añadir fruta picada.", "Desayuno", "Postre"),
            Receta("Huevos Revueltos", "2 huevos, Sal, Aceite", "Freír los huevos en la sartén moviendo constantemente.", "Desayuno", "Principal"),
            Receta("Sopa de Pollo", "Pollo, Papas, Zanahoria, Agua", "Hervir el pollo con las verduras durante 40 minutos.", "Almuerzo", "Sopa"),
            Receta("Ensalada César", "Lechuga, Pollo, Crutones, Aderezo", "Mezclar los ingredientes en un bol y añadir aderezo.", "Almuerzo", "Ensalada"),
            Receta("Tacos de Carne", "Tortillas, Carne picada, Cebolla", "Cocinar la carne y servirla sobre las tortillas caliente.", "Cena", "Principal"),
            Receta("Crema de Verduras", "Zapallo, Zanahoria, Puerro", "Cocinar las verduras y licuarlas hasta que quede suave.", "Cena", "Sopa")
        )
    }

    // Estados para controlar los filtros seleccionados
    var momentoSeleccionado by remember { mutableStateOf("Todos") }
    var tipoSeleccionado by remember { mutableStateOf("Todos") }
    var recetaExpandida by remember { mutableStateOf<Receta?>(null) }

    val momentos = listOf("Todos", "Desayuno", "Almuerzo", "Cena")
    val tipos = listOf("Todos", "Sopa", "Ensalada", "Principal", "Postre")

    // Filtrar la lista según la selección del usuario
    val recetasFiltradas = listaRecetas.filter { receta ->
        (momentoSeleccionado == "Todos" || receta.momento == momentoSeleccionado) &&
        (tipoSeleccionado == "Todos" || receta.tipo == tipoSeleccionado)
    }

    Column(modifier = Modifier.fillMaxSize().padding(16.dp)) {
        Text("Mi Recetario Offline", fontSize = 24.sp, fontWeight = FontWeight.Bold, modifier = Modifier.padding(bottom = 16.dp))

        // Menú de Momentos del día (Desayuno, Almuerzo, Cena)
        Text("Momento del día:", fontWeight = FontWeight.SemiBold)
        LazyRow(horizontalArrangement = Arrangement.spacedBy(8.dp), modifier = Modifier.padding(vertical = 8.dp)) {
            items(momentos) { momento ->
                Button(
                    onClick = { momentoSeleccionado = momento },
                    colors = ButtonDefaults.buttonColors(
                        containerColor = if (momentoSeleccionado == momento) MaterialTheme.colorScheme.primary else Color.Gray
                    )
                ) {
                    Text(momento)
                }
            }
        }

        // Menú de Tipos de comida (Sopa, Ensalada, etc.)
        Text("Tipo de comida:", fontWeight = FontWeight.SemiBold)
        LazyRow(horizontalArrangement = Arrangement.spacedBy(8.dp), modifier = Modifier.padding(vertical = 8.dp)) {
            items(tipos) { tipo ->
                Button(
                    onClick = { tipoSeleccionado = tipo },
                    colors = ButtonDefaults.buttonColors(
                        containerColor = if (tipoSeleccionado == tipo) MaterialTheme.colorScheme.secondary else Color.Gray
                    )
                ) {
                    Text(tipo)
                }
            }
        }

        Spacer(modifier = Modifier.height(16.dp))

        // Lista de Recetas en pantalla
        LazyColumn(verticalArrangement = Arrangement.spacedBy(12.dp)) {
            items(recetasFiltradas) { receta ->
                Card(
                    modifier = Modifier.fillMaxWidth().clickable {
                        recetaExpandida = if (recetaExpandida == receta) null else receta
                    },
                    elevation = CardDefaults.cardModifierElevation(defaultElevation = 4.dp)
                ) {
                    Column(modifier = Modifier.padding(16.dp)) {
                        Text(receta.titulo, fontSize = 18.sp, fontWeight = FontWeight.Bold)
                        Text("${receta.momento} • ${receta.tipo}", fontSize = 12.sp, color = Color.Gray)
                        
                        // Si el usuario hace clic en la tarjeta, se muestran los detalles
                        if (recetaExpandida == receta) {
                            Spacer(modifier = Modifier.height(8.dp))
                            Text("Ingredientes:", fontWeight = FontWeight.Bold, fontSize = 14.sp)
                            Text(receta.ingredientes, fontSize = 14.sp)
                            Spacer(modifier = Modifier.height(4.dp))
                            Text("Preparación:", fontWeight = FontWeight.Bold, fontSize = 14.sp)
                            Text(receta.preparacion, fontSize = 14.sp)
                        }
                    }
                }
            }
        }
    }
}
