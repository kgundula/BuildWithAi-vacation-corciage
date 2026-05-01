# BuildWithAi-vacation-corciage


Here is your complete, end-to-end **Build With AI Master Runbook**. 

This runbook is designed for the stage. It takes you from an empty IDE to a fully functioning, agent-driven Android application. It utilizes **AntiGravity IDE**, the **Java ADK (Embedded via Kotlin)**, and the **Google Stitch MCP** for autonomous UI generation.

Print this out or keep it on a secondary screen. All you need to do is copy and paste the prompts into your AntiGravity IDE command bar.

---

# 🚀 Runbook: Vacation Concierge Live Build

### 🎤 Pre-Show Checklist
*   Open **AntiGravity IDE** (`antigravity.google`).
*   Create a blank Android Jetpack Compose project.
*   Ensure the **Stitch MCP** extension is enabled in your IDE settings.
*   Ensure your Gemini API key is securely added to your `local.properties` or `BuildConfig`.

---

## ⚙️ STAGE 1: Architecture & Scaffolding
**Goal:** Set up dependencies and the MVVM directory structure.
**Action:** Paste this into the AntiGravity IDE AI Assistant.

> **Prompt 1: Project Initialization**
> "I am building an Android app called 'Vacation Concierge' using Jetpack Compose. We will use an Embedded Agent architecture with the Google ADK. Please initialize the project:
> 1. Update `app/build.gradle.kts` with dependencies for Jetpack Compose, Compose Navigation, Coroutines, `kotlinx-serialization-json`, and the Google ADK Java SDK.
> 2. Create the following package directories: `ui/`, `viewmodel/`, `agent/`, and `model/`.
> 3. Inside the `ui/` folder, create three completely empty Jetpack Compose Kotlin files: `HomeScreen.kt`, `AiChatScreen.kt`, and `ItineraryScreen.kt`. We will populate these later."

---

## 🧠 STAGE 2: Building the Embedded Brain & Data Flows
**Goal:** Create the data models, the ADK Agent (which will dynamically generate our JSON itineraries), and the ViewModel.
**Action:** Paste this single, powerful prompt into AntiGravity IDE.

> **Prompt 2: The Agentic Brain and ViewModel**
> "Act as an expert Kotlin developer. I need to build the embedded AI brain and ViewModel for this app. Please write the following files:
> 
> **1. Data Models (in `model/`):**
> Create `@Serializable` data class `DailyItinerary(val time: String, val activity: String, val description: String)`. 
> Create data class `ChatMessage(val text: String, val isFromUser: Boolean)`.
> 
> **2. The Embedded Agent (in `agent/ConciergeAgent.kt`):**
> - Create a `MutableStateFlow<List<DailyItinerary>>` that initially emits `emptyList()`. Expose it as a public `StateFlow`.
> - Create an ADK Custom Tool named `display_itinerary`. It must accept a single parameter: `eventsJson` (a strict JSON array string). Inside the tool, parse `eventsJson` into a `List<DailyItinerary>` using `kotlinx.serialization`, update the `MutableStateFlow`, and return a success string.
> - Initialize the ADK `LlmAgent` using `gemini-2.5-flash`.
> - **Crucial System Instruction:** Set the agent's instruction to: *'You are an elite travel concierge. When a user asks to plan a trip, YOU must dream up a highly curated full-day itinerary. Format your itinerary STRICTLY as a JSON array of objects (each with time, activity, and description) and pass it directly into the display_itinerary tool.'*
> - Write a `suspend fun processUserInput(input: String): String` to run the agent and return the final text.
> 
> **3. The ViewModel (in `viewmodel/ConciergeViewModel.kt`):**
> - Instantiate `ConciergeAgent`.
> - Expose `val itineraryFlow = agent.itineraryFlow`.
> - Create a `MutableStateFlow<List<ChatMessage>>` for chat history (expose as `StateFlow`).
> - Write `fun sendMessage(userInput: String)` that adds the user's text to the chat flow, launches a coroutine to call `agent.processUserInput(userInput)`, and then adds the agent's text response to the chat flow."

*🎤 **Stage Pitch while generating:** "We aren't building a chatbot. We are embedding the Google ADK directly into the Android client. The app itself is an autonomous agent. When we ask for a trip, Gemini doesn't just reply with text—it dreams up the itinerary, formats it as strict JSON, and executes a local Kotlin function to push that data into our app's memory stream."*

---

## 🪄 STAGE 3: The Magic UI Generation (Stitch MCP)
**Goal:** Use the Model Context Protocol to autonomously design the UI and wire it to the ViewModel streams.
**Action:** Paste this into AntiGravity IDE. The IDE will contact Google Stitch.

> **Prompt 3: UI Generation via Stitch MCP**
> "Now, use the **Google Stitch MCP** to design our Jetpack Compose UI and wire it directly to `ConciergeViewModel`. Generate the code and inject it into our empty files:
> 
> **1. HomeScreen.kt (via Stitch MCP):** 
> Design an 'anti-gravity' home screen with a soft ocean-blue gradient. Include a personalized greeting, a horizontally scrolling row of floating destination cards (no borders, soft expanded drop-shadows, 24dp rounded corners), and a glassmorphism (translucent) 'Ask the AI' container at the bottom. 
> *Wiring:* The 'Ask the AI' button should accept a lambda `onNavigateToChat`.
> 
> **2. AiChatScreen.kt (via Stitch MCP):** 
> Design an 'anti-gravity' chat interface. Use a transparent top app bar with background blur. AI chat bubbles must be floating, translucent white cards. User bubbles should be vibrant and right-aligned. The input area must be an unattached, floating pill shape at the bottom.
> *Wiring:* Pass in `viewModel: ConciergeViewModel`. Bind the text input to `viewModel.sendMessage()`. Observe `viewModel.chatMessages` to populate the chat bubbles.
> 
> **3. ItineraryScreen.kt (via Stitch MCP):** 
> Design a vertical timeline layout. Place a continuous, glowing 'stitch' line down the left side with dots for times. Stack 'Event Cards' on the right that hover with soft drop-shadows. 
> *Wiring:* Pass in `viewModel: ConciergeViewModel`. Observe `viewModel.itineraryFlow` to dynamically populate these cards based on the AI's JSON output."

*🎤 **Stage Pitch while generating:** "This is where we redefine development. I am not leaving my IDE to design the app. I am using the Stitch MCP. My IDE is currently talking to the Google Stitch design agent, requesting a complex 'anti-gravity' Jetpack Compose layout, receiving the code, and autonomously wiring it to the complex ADK data streams we just built."*

---

## 🗺️ STAGE 4: Navigation Assembly
**Goal:** Tie the generated screens together in `MainActivity`.
**Action:** Paste this final prompt to complete the app.

> **Prompt 4: MainActivity Setup**
> "Write the `MainActivity.kt` file. 
> 1. Set up a `NavHost` with `compose-navigation`.
> 2. Initialize a `viewModel` instance using `viewModels<ConciergeViewModel>()`.
> 3. Define the three routes: `Home`, `Chat`, and `Itinerary`.
> 4. For the `Home` route, pass navigation lambdas to transition to the Chat screen.
> 5. **Crucial Logic:** Inside the `Chat` composable block, use a `LaunchedEffect` that observes `viewModel.itineraryFlow`. If the flow emits a list that is NOT empty (meaning the ADK Agent successfully executed the tool and generated a trip), automatically navigate the user from the Chat screen to the `Itinerary` route."

---

## 🎉 THE LIVE DEMO EXECUTION
You are now ready to hit **Run** on the emulator.

1. **Show the Home Screen:** Point out the glassmorphism and floating cards generated by Stitch.
2. **Click "Ask the AI":** Transition to the Chat Screen.
3. **Type the Prompt:** *"Plan a 3-day trip to Tokyo."*
4. **The Magic Moment:** The UI will show the user message. The embedded Gemini Agent will process the request, trigger the JSON formatting tool, update the StateFlow, and **BAM**—the app will automatically snap to the `ItineraryScreen`, revealing a beautiful, dynamically generated, anti-gravity timeline of a trip to Tokyo.

Take your applause! 👏 

