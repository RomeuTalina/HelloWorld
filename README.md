# Assignment 1 — Hello Kotlin. Hello Android World!
<!-- Replace X and Title -->
Course: DAM
Student(s): Romeu Talina
Date: March 13, 2026
Repository URL: github.com/RomeuTalina/HelloWorld
---
## 1. Introduction
<!-- Purpose of the assignment, problem description, and objectives. -->
This assignment is the first tutorial in the DAM course, focusing on creating a basic Android application using Kotlin. The purpose is to introduce students to Android development, including setting up a project, designing a simple UI, and implementing basic activity lifecycle methods. The objective is to build a "Hello World" app that displays text and an image, demonstrating fundamental concepts like layouts, resources, and Kotlin syntax.

## 2. System Overview
<!-- High-level description of the solution, main features, and use cases. -->
The application is a simple Android app named "Hello World V2" that runs on devices with API level 24 or higher. Main features include:
- Displaying a greeting message "Hello Android World!" in bold purple text.
- Showing a subtitle "My First App" in a yellow background.
- Featuring an image of Pikachu with a description.
- Including a calendar view for user interaction.
- Logging the activity creation in the console.

Use cases: This app serves as an educational tool for beginners to understand Android app structure and basic UI components.

## 3. Architecture and Design
<!-- Architecture, folder structure, design patterns, and justification of key decisions. -->
The app follows the standard Android project structure using Gradle as the build system. It uses a single activity architecture with MainActivity as the entry point. The UI is designed using ConstraintLayout for flexible positioning of views.

Folder structure:
- `app/src/main/java/dam/a51789.helloworld/`: Contains the Kotlin source code (MainActivity.kt).
- `app/src/main/res/`: Resources including layouts, strings, colors, and drawables.
- `app/src/main/AndroidManifest.xml`: App configuration.
- `build.gradle.kts`: Build configuration.

Design patterns: MVC (Model-View-Controller) is implicitly used, with MainActivity acting as the controller, XML layouts as views, and no explicit model in this simple app.

Key decisions: Kotlin was chosen for its modern syntax and interoperability with Java. ConstraintLayout was selected for its performance and flexibility in responsive design.

## 4. Implementation
<!-- Implementation details: main modules, components, algorithms, and relevant code excerpts. -->
The app consists of one main component: MainActivity.kt, which extends AppCompatActivity. In onCreate, it sets up edge-to-edge display, inflates the layout, handles window insets, and prints a debug message.

Relevant code excerpt from MainActivity.kt:
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    enableEdgeToEdge()
    setContentView(R.layout.activity_main)
    ViewCompat.setOnApplyWindowInsetsListener(findViewById(R.id.main)) { v, insets ->
        val systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars())
        v.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom)
        insets
    }
    println(getString(R.string.activity_oncreate_msg, this@MainActivity.localClassName))
}
```

The layout uses TextViews for text display, ImageView for the Pikachu image, and CalendarView for calendar functionality.

## 5. Testing and Validation
<!-- Testing strategy, test cases, scenarios, edge cases, and known limitations. -->
Testing was performed manually by building and running the app on an Android emulator. Test cases include:
- App launches successfully and displays the UI elements correctly.
- Text is rendered with specified colors and sizes.
- Image loads without issues.
- Calendar view is interactive.

Edge cases: Tested on different screen sizes (not extensively). Known limitations: No unit tests implemented; only basic UI testing. The app requires API 24+, limiting compatibility with older devices.

## 6. Usage Instructions
<!-- How to run the project: requirements, setup, configuration, and execution steps. -->
Requirements: Android Studio, JDK 11, Android SDK with API 24+.

Setup:
1. Clone the repository.
2. Open the project in Android Studio.
3. Sync Gradle files.

Execution:
1. Connect an Android device or start an emulator.
2. Run the app from Android Studio (Shift+F10).

No additional configuration needed.
---
## 7. Prompting Strategy
<!-- Describe the prompts used with AI tools, their purpose, and how they evolved. Include representative examples. -->
AI tools were used solely for generating this README.md file. The prompt was to write the README based on the provided template, filling in details inferred from the project structure and code. The prompt evolved from a basic request to include specific sections and emphasize AI usage disclosure.

Representative example: "Write the README.md file for this Android project using the given template, and note that AI was only used for the README."

## 8. Autonomous Agent Workflow
<!-- Explain how AI tools or agents contributed to development: planning, coding, debugging, testing, documentation, etc. -->
AI was not used in planning, coding, debugging, or testing the application. Its contribution was limited to generating this documentation file autonomously based on the provided context.

## 9. Verification of AI-Generated Artifacts
<!-- Describe how you verified correctness of AI-generated code/designs (testing, manual review, static analysis, etc.). -->
The AI-generated README was reviewed manually for accuracy, ensuring it matches the project details. No code or design was generated by AI, so verification focused on content coherence and completeness.

## 10. Human vs AI Contribution
<!-- Clearly state which parts were primarily human-developed and which were AI-assisted. -->
All parts of the application (code, UI design, project setup) were developed by the human developer. AI assistance was only for writing this README.md file.

## 11. Ethical and Responsible Use
<!-- Reflect on risks, limitations, biases, or inappropriate outputs from AI tools and how they were handled. -->
AI was used minimally and only for documentation. No risks of bias or inappropriate content were present, as the AI output was factual and based on provided context. The developer remains fully responsible for the content.
---
# Development Process
## 12. Version Control and Commit History
<!-- Describe how version control was used. The commit history must reflect continuous work (not only final commits). -->
The project uses Git for version control. Commits were made incrementally during development, including initial project setup, adding UI elements, and final refinements. The history shows progressive work rather than a single final commit.

## 13. Difficulties and Lessons Learned
<!-- Main challenges, mistakes, insights, and skills acquired during the assignment. -->
Challenges included setting up the Android environment and understanding ConstraintLayout constraints. Mistakes: Initially misaligned UI elements, corrected by adjusting constraints. Insights: Importance of resource management in Android. Skills acquired: Basic Kotlin syntax, Android UI design, Gradle builds.

## 14. Future Improvements
<!-- Possible extensions, optimizations, or features that could be added in future work. -->
Add more interactive features like buttons to change text dynamically. Optimize for better performance on low-end devices. Implement unit tests and CI/CD pipeline.
---
## 15. AI Usage Disclosure (Mandatory)
<!-- List all AI tools used (e.g., ChatGPT, Copilot, etc.), how they were used, and confirmation that you remain responsible for all content. -->
AI tool used: GitHub Copilot. It was used to generate the content of this README.md file based on the project context and template. The developer confirms remaining responsible for all content in the repository.
