com.cqlpro.app






# C.
Cql pro database

package com.cqlpro.app

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            CQLProApp()
        }
    }
}

@Composable
fun CQLProApp() {
    var selectedTab by remember {
        mutableStateOf("Översikt")
    }

    MaterialTheme {
        Scaffold(
            topBar = {
                TopAppBar(
                    title = { Text("CQL Pro") }
                )
            }
        ) { padding ->
            Column(
                modifier = Modifier
                    .padding(padding)
                    .padding(20.dp)
            ) {
                Text(
                    "Your Digital Life. Protected.",
                    style = MaterialTheme.typography.headlineSmall
                )

                Spacer(Modifier.height(20.dp))

                Button(onClick = {
                    selectedTab = "Dokumentvalv"
                }) {
                    Text("Öppna dokumentvalv")
                }

                Button(onClick = {
                    selectedTab = "Säkerhetsanalys"
                }) {
                    Text("Säkerhetsanalys")
                }

                Button(onClick = {
                    selectedTab = "Admin"
                }) {
                    Text("Administratör")
                }

                Spacer(Modifier.height(20.dp))

                Text("Aktuell vy: $selectedTab")
            }
        }
    }
}

package com.cqlpro.app

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            CQLProApp()
        }
    }
}

@Composable
fun CQLProApp() {
    var selectedTab by remember {
        mutableStateOf("Översikt")
    }

    MaterialTheme {
        Scaffold(
            topBar = {
                TopAppBar(
                    title = { Text("CQL Pro") }
                )
            }
        ) { padding ->
            Column(
                modifier = Modifier
                    .padding(padding)
                    .padding(20.dp)
            ) {
                Text(
                    "Your Digital Life. Protected.",
                    style = MaterialTheme.typography.headlineSmall
                )

                Spacer(Modifier.height(20.dp))

                Button(onClick = {
                    selectedTab = "Dokumentvalv"
                }) {
                    Text("Öppna dokumentvalv")
                }

                Button(onClick = {
                    selectedTab = "Säkerhetsanalys"
                }) {
                    Text("Säkerhetsanalys")
                }

                Button(onClick = {
                    selectedTab = "Admin"
                }) {
                    Text("Administratör")
                }

                Spacer(Modifier.height(20.dp))

                Text("Aktuell vy: $selectedTab")
            }
        }
    }
}