# Clean Architecture in Eko Translate

Eko Translate implements Clean Architecture principles to ensure the application remains maintainable, testable, and scalable. This page explains how these principles are applied throughout the codebase.

## Overview

Clean Architecture organizes code into concentric layers, with dependencies pointing inward:

![Clean Architecture Diagram](https://github.com/abgolor/building-with-omeifeAI-hackathon/blob/master/images/clean_architecture_diagram.png)

Eko Translate follows a four-layer implementation:

1. **Presentation Layer** - UI components and ViewModels
2. **Domain Layer** - Business logic and use cases
3. **Data Layer** - Repositories and data sources
4. **Framework Layer** - Android system interactions and third-party libraries

## Layer Details

### Presentation Layer

The outermost layer containing all UI components:

- **Activities & Fragments** - Container components
- **Compose UI** - Declarative UI components
- **ViewModels** - Presentation logic and state holders
- **UI State** - Immutable state objects
- **UI Events** - User interactions

Key components:
- `ChatScreen.kt` - Main translation interface
- `TranslationViewModel.kt` - Manages translation state and user interactions

Dependencies:
- Depends on the Domain layer
- Uses Jetpack Compose for UI rendering
- Uses ViewModels for state management

### Domain Layer

The business logic center of the application:

- **Use Cases** - Single-responsibility actions
- **Entities** - Core business models
- **Repositories (Interfaces)** - Data access contracts

Key components:
- `TranslateTextUseCase.kt` - Translates text using the repository
- `ChatMessage.kt` - Core entity representing a chat message
- `TranslationViewModel.kt` - Interface for data operations

Dependencies:
- No dependencies on outer layers
- Pure Kotlin with no Android dependencies
- Coroutines for asynchronous operations

### Data Layer

Implements data access and storage:

- **Repository Implementations** - Concrete implementations of domain interfaces
- **Data Sources** - API and local storage access
- **DTOs** - Data transfer objects for external services

Key components:
- `TranslationRepositoryImpl.kt` - Implements the repository interface
- `TranslationApiService.kt` - Handles API communication

Dependencies:
- Depends on the Domain layer for interfaces
- Depends on the Framework layer for API implementation
- Uses Retrofit for network requests

### Framework Layer

Handles external interactions:

- **API Services** - Retrofit interfaces
- **Utils** - System-level utilities

Key components:
- `TranslationApiService.kt` - Retrofit service interface
- `NetworkObserver.kt` - Network connectivity helpers

Dependencies:
- Android Framework
- Third-party libraries (Retrofit, etc.)

## Dependency Flow

The most important aspect of Clean Architecture is the dependency rule:

> Source code dependencies point only inward, toward higher-level policies.

In Eko Translate:
- Presentation depends on Domain
- Data depends on Domain
- Framework is depended upon by Data
- Domain depends on nothing (except standard language features)

## Dependency Injection

Dependency injection reinforces Clean Architecture by:

1. Providing instances of outer layers to inner layers
2. Allowing easy substitution for testing
3. Decoupling concrete implementations from interfaces

Implementation:
- Hilt for dependency injection
- Module structure parallels architectural layers
- Test doubles easily swapped in test environment

## Testing Strategy (Upcoming)

While comprehensive tests haven't been implemented in the current version, they are planned for upcoming releases. The testing strategy will follow Clean Architecture principles:

1. **Unit Tests**
   - Domain layer: Test use cases and business logic in isolation
   - Data layer: Test repository implementations with mocked data sources
   - Presentation layer: Test ViewModels with mocked repositories

2. **Integration Tests**
   - Test interactions between layers
   - Verify data flow from API to UI

3. **UI Tests**
   - Test user flows using Espresso and Compose testing
   - Verify UI renders correctly based on different states

The Clean Architecture design makes testing easier by:
- Isolating business logic from framework dependencies
- Using interfaces for easy mocking
- Enforcing single responsibility principle

## Benefits in Eko Translate

Clean Architecture provides specific advantages for our translation app:

1. **API Independence** - We can switch translation providers with minimal changes
2. **Testability** - Business logic is testable without Android dependencies
3. **Feature Development** - New features can be developed in isolation
4. **Maintainability** - Changes in one layer don't affect others
5. **Future-Proofing** - Architecture is prepared for planned features like offline support

## Planned Features

In future releases, Eko Translate will include:
- **Offline Support** - Data layer will be extended to handle local caching

## Code Examples

### Translation ViewModel

```kotlin
@HiltViewModel
class TranslationViewModel @Inject constructor(
    private val repository: TranslationRepository
) : ViewModel() {

    // UI State
    private val _chatMessages = MutableStateFlow<List<ChatMessage>>(emptyList())
    val chatMessages: StateFlow<List<ChatMessage>> = _chatMessages.asStateFlow()
    
    // Active jobs
    private var activeTranslationJob: Job? = null

    /**
     * Sends a user message for translation and handles the response.
     *
     * @param userMessage The text to translate
     * @param sourceLanguage Language code of the original text
     * @param targetLanguage Language code of the desired translation
     * @param onTranslationStateChange Callback to notify UI of translation state changes
     * @param onTranslationComplete Optional callback when translation is successfully completed
     */
    fun sendMessage(
        userMessage: String,
        sourceLanguage: String,
        targetLanguage: String,
        onTranslationStateChange: (Boolean) -> Unit,
        onTranslationComplete: () -> Unit = {}
    ) {
        // Cancel any ongoing translation
        cancelActiveTranslation()

        // Launch translation in a coroutine
        activeTranslationJob = viewModelScope.launch {
            try {
                val request = TranslationRequest(
                    text = userMessage,
                    sourceLanguage = sourceLanguage,
                    targetLanguage = targetLanguage
                )

                val result = repository.translateText(request)

                result.fold(
                    onSuccess = { translatedText ->
                        // Replace loading message with translation result
                        replaceLoadingMessageWithResult(
                            message = translatedText,
                            status = ResponseStatus.SUCCESS
                        )
                        onTranslationComplete()
                    },
                    onFailure = { error ->
                        handleTranslationError(error)
                    }
                )
            } finally {
                onTranslationStateChange(false)
            }
        }
    }

    /**
     * Cancels any ongoing translation request.
     */
    fun cancelActiveTranslation() {
        activeTranslationJob?.cancel()
        activeTranslationJob = null

        // If there's a loading message, update it to show cancellation
        val messages = _chatMessages.value
        val loadingMessageIndex = messages.indexOfLast { it.isLoading }

        if (loadingMessageIndex != -1) {
            val updatedMessages = messages.toMutableList()
            updatedMessages[loadingMessageIndex] = updatedMessages[loadingMessageIndex].copy(
                content = "Translation cancelled",
                status = ResponseStatus.CANCELLED,
                isLoading = false
            )
            _chatMessages.value = updatedMessages
        }
    }

    /**
     * Replaces the current loading message with the final translation result.
     *
     * @param message The translated text
     * @param status Status of the translation
     */
    private fun replaceLoadingMessageWithResult(message: String, status: ResponseStatus) {
        _chatMessages.value = _chatMessages.value.dropLast(1) + ChatMessage(
            content = message,
            author = ChatUser.OMEIFE_AI,
            status = status
        )
    }

    /**
     * Handles translation errors based on the exception type.
     *
     * @param error The error that occurred during translation
     */
    private fun handleTranslationError(error: Throwable) {
        val status = when (error) {
            is CancellationException -> ResponseStatus.CANCELLED
            else -> ResponseStatus.FAILED
        }

        val errorMessage = when (error) {
            is CancellationException -> "Translation cancelled"
            else -> "Translation failed: ${error.message ?: "Unknown error"}"
        }

        replaceLoadingMessageWithResult(
            message = errorMessage,
            status = status
        )
    }
}
```

### Data Layer (Repository Implementation)

```kotlin
@Singleton
class TranslationRepositoryImpl @Inject constructor(
    private val apiService: TranslationApiService
) : TranslationRepository {

    override suspend fun translateText(request: TranslationRequest): Result<String> {
        return try {
            // Create API request model
            val apiRequest = ApiTranslationRequest(
                text = request.text,
                sourceLanguage = request.sourceLanguage,
                targetLanguage = request.targetLanguage
            )

            // Execute translation API call
            val response = apiService.translate(apiRequest)

            // Process response
            if (response.status == "success" && response.data != null) {
                Result.success(response.data.translatedText)
            } else {
                Result.failure(Exception("Translation failed: ${response.message ?: "Unknown error"}"))
            }
        } catch (e: CancellationException) {
            throw e // Ensure coroutine cancellations are propagated properly
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
}
```

## Further Reading

- [[The Clean Architecture by Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [[Android Architecture Components](https://developer.android.com/topic/libraries/architecture)](https://developer.android.com/topic/libraries/architecture)
- [[Eko Translate Architecture Decisions](https://claude.ai/chat/Architecture-Decisions.md)](Architecture-Decisions.md)

---

*For questions about implementation details, please refer to the code documentation or open an issue in the repository.*