This is Android Project 
//code 



package com.example.democomposenew
import android.os.Bundle
import androidx.ac6vity.ComponentAc6vity
import androidx.ac6vity.compose.setContent
import androidx.ac6vity.enableEdgeToEdge
import androidx.compose.founda6on.background
import androidx.compose.founda6on.layout.*
import androidx.compose.material3.BuAon
import androidx.compose.material3.Text
import androidx.compose.material3.TextField
import androidx.compose.run6me.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import androidx.compose.ui.tooling.preview.Preview
import com.example.democomposenew.ui.theme.DemoComposenewTheme
class LoginDM : ComponentAc6vity() {
override fun onCreate(savedInstanceState: Bundle?) {
super .onCreate(savedInstanceState)
enableEdgeToEdge()
setContent {
DemoComposenewTheme {
Detail()
}
}
}
}
@Composable
fun Detail() {
var enter by remember { mutableStateOf("") }
// PARENT COLUMN — centers everything
Column(
modifier = Modifier
.fillMaxSize()
.padding(20.dp),
horizontalAlignment = Alignment.CenterHorizontally, ver6calArrangement = Arrangement.Center // center horizontally
// center ver6cally
) {
// TOP HEADING
Text(
text = "Ayush",
fontSize = 40.sp,
fontWeight = FontWeight.Bold,
color = Color.White,
modifier = Modifier
.fillMaxWidth()
.background(Color.Gray)
.padding(16.dp)
)
Spacer(modifier = Modifier.height(20.dp))
// INNER COLUMN — stays LEFT aligned
Column(
modifier = Modifier
.fillMaxWidth()
) {
Text("Hostel name", fontWeight = FontWeight.SemiBold)
Text("Campus hostel BH6", modifier = Modifier.padding(boAom = 8.dp))
Text("Name", fontWeight = FontWeight.SemiBold)
Text("Ayush", modifier = Modifier.padding(boAom = 8.dp))
Text("Registra6on Number", fontWeight = FontWeight.SemiBold)
Text("12311916", modifier = Modifier.padding(boAom = 8.dp))
Text("Check Hostel", fontWeight = FontWeight.SemiBold)
TextField(
value = enter,
onValueChange = { enter = it },
modifier = Modifier
.fillMaxWidth()
.padding(top = 8.dp)
)
BuAon(
onClick = {},
modifier = Modifier.padding(top = 20.dp)
) {
Text("Book now", fontSize = 24.sp)
}
}
}
}
@Preview(showBackground = true)
@Composable
fun Gree6ngPreview() {
DemoComposenewTheme {
Detail()
}
}
