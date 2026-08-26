# app-src-main-java-com-apex-assistant-ui-home-HomeScreen.kt
package com.apex.assistant.ui.home

import androidx.compose.animation.core.RepeatMode
import androidx.compose.animation.core.animateFloat
import androidx.compose.animation.core.infiniteRepeatable
import androidx.compose.animation.core.rememberInfiniteTransition
import androidx.compose.animation.core.tween
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Mic
import androidx.compose.material.icons.filled.Send
import androidx.compose.material.icons.filled.Settings
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Brush
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import androidx.lifecycle.viewmodel.compose.viewModel
import com.apex.assistant.ui.theme.ApexBlack
import com.apex.assistant.ui.theme.ApexRed
import com.apex.assistant.ui.theme.ApexRedGlow
import com.apex.assistant.ui.theme.ApexWhite

@Composable
fun HomeScreen(
    onOpenSettings: () -> Unit,
    viewModel: HomeViewModel = viewModel()
) {
    val context = LocalContext.current
    val apexState by viewModel.apexState.collectAsState()
    val statusText by viewModel.statusText.collectAsState()
    val messages by viewModel.messages.collectAsState()
    var inputText by remember { mutableStateOf("") }

    LaunchedEffect(Unit) {
        viewModel.initVoice(context)
    }

    Box(
        modifier = Modifier
            .fillMaxSize()
            .background(ApexBlack)
    ) {
        Column(modifier = Modifier.fillMaxSize()) {

            TopBar(onOpenSettings = onOpenSettings)

            ApexOrb(
                state = apexState,
                statusText = statusText,
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(vertical = 24.dp)
            )

            LazyColumn(
                modifier = Modifier
                    .weight(1f)
                    .fillMaxWidth()
                    .padding(horizontal = 16.dp),
                verticalArrangement = Arrangement.spacedBy(10.dp)
            ) {
                items(messages) { message ->
                    ChatBubble(message)
                }
            }

            InputBar(
                inputText = inputText,
                onInputChange = { inputText = it },
                onSend = {
                    if (inputText.isNotBlank()) {
                        viewModel.onUserInput(inputText)
                        inputText = ""
                    }
                },
                onMicClick = { viewModel.startListening() },
                isListening = apexState == ApexState.ECOUTE
            )
        }
    }
}

@Composable
private fun TopBar(onOpenSettings: () -> Unit) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .padding(horizontal = 20.dp, vertical = 16.dp),
        horizontalArrangement = Arrangement.SpaceBetween,
        verticalAlignment = Alignment.CenterVertically
    ) {
        Text(
            text = "APEX",
            color = ApexWhite,
            fontSize = 20.sp,
            fontWeight = FontWeight.Bold,
            letterSpacing = 4.sp
        )
        IconButton(onClick = onOpenSettings) {
            Icon(Icons.Filled.Settings, contentDescription = "Réglages", tint = ApexWhite)
        }
    }
}

@Composable
private fun ApexOrb(
    state: ApexState,
    statusText: String,
    modifier: Modifier = Modifier
) {
    val infiniteTransition = rememberInfiniteTransition(label = "apex_pulse")
    val pulse by infiniteTransition.animateFloat(
        initialValue = 0.85f,
        targetValue = 1f,
        animationSpec = infiniteRepeatable(
            animation = tween(
                durationMillis = when (state) {
                    ApexState.ECOUTE -> 500
                    ApexState.ANALYSE -> 700
                    ApexState.ACTION -> 350
                    ApexState.REPONSE -> 900
                    ApexState.VEILLE -> 1800
                }
            ),
            repeatMode = RepeatMode.Reverse
        ),
        label = "pulse_scale"
    )

    val orbColor = when (state) {
        ApexState.VEILLE -> ApexRed.copy(alpha = 0.35f)
        ApexState.ECOUTE -> ApexRedGlow
        ApexState.ANALYSE -> ApexRed
        ApexState.ACTION -> ApexRedGlow
        ApexState.REPONSE -> ApexRed
    }

    Column(
        modifier = modifier,
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Box(
            modifier = Modifier
                .size((140 * pulse).dp)
                .clip(CircleShape)
                .background(
                    Brush.radialGradient(
                        colors = listOf(orbColor, Color.Transparent)
                    )
                ),
            contentAlignment = Alignment.Center
        ) {
            Box(
                modifier = Modifier
                    .size(70.dp)
                    .clip(CircleShape)
                    .background(orbColor)
            )
        }

        Spacer(modifier = Modifier.height(16.dp))

        Text(
            text = stateLabel(state),
            color = ApexWhite,
            fontSize = 14.sp,
            letterSpacing = 2.sp,
            fontWeight = FontWeight.Medium
        )
        Text(
            text = statusText,
            color = ApexWhite.copy(alpha = 0.6f),
            fontSize = 12.sp
        )
    }
}

private fun stateLabel(state: ApexState): String = when (state) {
    ApexState.VEILLE -> "VEILLE"
    ApexState.ECOUTE -> "ÉCOUTE"
    ApexState.ANALYSE -> "ANALYSE"
    ApexState.ACTION -> "ACTION"
    ApexState.REPONSE -> "RÉPONSE"
}

@Composable
private fun ChatBubble(message: ChatMessage) {
    val bubbleColor = if (message.isFromUser) Color(0xFF1A1A22) else Color(0xFF15060A)
    val alignment = if (message.isFromUser) Alignment.CenterEnd else Alignment.CenterStart

    Box(modifier = Modifier.fillMaxWidth(), contentAlignment = alignment) {
        Box(
            modifier = Modifier
                .clip(RoundedCornerShape(14.dp))
                .background(bubbleColor)
                .padding(horizontal = 14.dp, vertical = 10.dp)
                .widthIn(max = 280.dp)
        ) {
            Text(text = message.text, color = ApexWhite, fontSize = 14.sp)
        }
    }
}

@Composable
private fun InputBar(
    inputText: String,
    onInputChange: (String) -> Unit,
    onSend: () -> Unit,
    onMicClick: () -> Unit,
    isListening: Boolean
) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .padding(12.dp),
        verticalAlignment = Alignment.CenterVertically,
        horizontalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        IconButton(onClick = onMicClick) {
            Icon(
                Icons.Filled.Mic,
                contentDescription = "Parler à Apex",
                tint = if (isListening) ApexRedGlow else ApexWhite
            )
        }

        OutlinedTextField(
            value = inputText,
            onValueChange = onInputChange,
            modifier = Modifier.weight(1f),
            placeholder = { Text("Écris à Apex…", color = ApexWhite.copy(alpha = 0.4f)) },
            colors = OutlinedTextFieldDefaults.colors(
                focusedTextColor = ApexWhite,
                unfocusedTextColor = ApexWhite,
                focusedBorderColor = ApexRed,
                unfocusedBorderColor = ApexWhite.copy(alpha = 0.2f),
                cursorColor = ApexRed
            ),
            singleLine = true
        )

        IconButton(onClick = onSend) {
            Icon(Icons.Filled.Send, contentDescription = "Envoyer", tint = ApexRed)
        }
    }
}
