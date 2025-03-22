# Clean Architecture in Eko Translate

Eko Translate implements Clean Architecture principles to ensure the application remains maintainable, testable, and scalable. This page explains how these principles are applied throughout the codebase.

## Overview

Clean Architecture organizes code into concentric layers, with dependencies pointing inward:

![Clean Architecture Diagram](https://github.com/abgolor/building-with-omeifeAI-hackathon/wiki/images/clean-architecture-diagram.png)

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
- `TranslationScreen.kt` - Main translation interface
- `TranslationViewModel.kt` - Manages translation state and user interactions
- `ChatUiState.kt` - Holds the current UI state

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
- `Message.kt` - Core entity representing a chat message
- `TranslationRepository.kt` - Interface for data operations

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
- `OmeifeApiDataSource.kt` - Handles API communication
- `LocalCacheDataSource.kt` - Manages local caching

Dependencies:
- Depends on the Domain layer for interfaces
- Depends on the Framework layer for API/storage implementation
- Uses Retrofit for network requests

### Framework Layer

Handles external interactions:

- **API Services** - Retrofit interfaces
- **Database** - Room database implementation
- **Utils** - System-level utilities

Key components:
- `OmeifeApiService.kt` - Retrofit service interface
- `TranslationDatabase.kt` - Room database implementation
- `NetworkUtils.kt` - Network connectivity helpers

Dependencies:
- Android Framework
- Third-party libraries (Retrofit, Room, etc.)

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

## Benefits in Eko Translate

Clean Architecture provides specific advantages for our translation app:

1. **API Independence** - We can switch translation providers with minimal changes
2. **Testability** - Business logic is testable without Android dependencies
3. **Offline Support** - Data layer handles caching transparently to the UI
4. **Feature Development** - New features can be developed in isolation
5. **Maintainability** - Changes in one layer don't affect others

## Code Examples

### Domain Layer (Use Case)

```kotlin
class TranslateTextUseCase @Inject constructor(
    private val translationRepository: TranslationRepository
) {
    suspend operator fun invoke(text: String, sourceLanguage: String, targetLanguage: String): Result<Translation> {
        return translationRepository.translateText(text, sourceLanguage, targetLanguage)
    }
}
```

### Data Layer (Repository Implementation)

```kotlin
class TranslationRepositoryImpl @Inject constructor(
    private val apiDataSource: OmeifeApiDataSource,
    private val localDataSource: LocalCacheDataSource,
    private val networkUtils: NetworkUtils
) : TranslationRepository {
    
    override suspend fun translateText(text: String, sourceLanguage: String, targetLanguage: String): Result<Translation> {
        return if (networkUtils.isConnected()) {
            try {
                val result = apiDataSource.translateText(text, sourceLanguage, targetLanguage)
                localDataSource.cacheTranslation(result)
                Result.success(result)
            } catch (e: Exception) {
                Result.failure(e)
            }
        } else {
            val cachedResult = localDataSource.getCachedTranslation(text, sourceLanguage, targetLanguage)
            if (cachedResult != null) {
                Result.success(cachedResult)
            } else {
                Result.failure(NoConnectionException())
            }
        }
    }
}
```

## Further Reading

- [The Clean Architecture by Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Android Architecture Components](https://developer.android.com/topic/libraries/architecture)
- [Eko Translate Architecture Decisions](Architecture-Decisions.md)

---

*For questions about implementation details, please refer to the code documentation or open an issue in the repository.*