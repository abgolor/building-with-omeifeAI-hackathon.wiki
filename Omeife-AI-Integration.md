# Omeife AI Integration

This document outlines how EkoTranslate integrates with the Omeife AI translation service for English-to-Yoruba translations.

## Overview

[Omeife AI](https://omeife.ai) is an African language AI model specializing in machine translation between English and several Nigerian languages (Hausa, Yoruba, Igbo and Pidgin English). EkoTranslate leverages Omeife AI's API to power its English-to-Yoruba translation functionality.

## API Access

### Obtaining API Key

To access the Omeife AI translation service:

1. Register for an account at [https://omeife.ai/signup](https://omeife.ai/signup)
2. Login and verify your newly created account
3. Navigate to the Developer section in the menu
4. Generate an AuthToken for your project (Note: AuthToken is the same as API Key)
5. Important: Omeife AI does not store your AuthToken, so be sure to copy and store it securely to avoid needing to regenerate it

### Key Configuration

For development:
1. Add your API key to `local.properties`:
   ```properties
   OMEIFE_API_KEY=your_api_key_here
   ```

For production builds:
1. Configure the key as a secure environment variable in your CI/CD pipeline
2. Reference the environment variable in the build process

## API Implementation

### Service Interface

The translation service is defined in the `TranslationApiService` interface:

```kotlin
interface TranslationApiService {
    @POST("translate")
    suspend fun translate(@Body request: ApiTranslationRequest): ApiTranslationResponse
}
```

### Data Models

Request and response models for the Omeife API:

```kotlin
@JsonClass(generateAdapter = true)
data class ApiTranslationRequest(
    @Json(name = "text") val text: String,
    @Json(name = "from") val sourceLanguage: String,
    @Json(name = "to") val targetLanguage: String
)

@JsonClass(generateAdapter = true)
data class ApiTranslationResponse(
    @Json(name = "status") val status: String,
    @Json(name = "message") val message: String? = null,
    @Json(name = "data") val data: TranslationData? = null
)

@JsonClass(generateAdapter = true)
data class TranslationData(
    @Json(name = "translated_text") val translatedText: String,
    @Json(name = "detected_language") val detectedLanguage: String? = null,
    @Json(name = "confidence") val confidence: Float? = null
)
```

### API Configuration

The Retrofit service is configured as follows:

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {

    private const val BASE_URL = "https://apis.omeife.ai/api/v1/user/developer/"

    /**
     * Provides the API key for the OmeifeAI API.
     * In a real application, this should come from a secure source like BuildConfig or encrypted storage.
     */
    @Provides
    @Singleton
    fun provideApiKey(secureKeyRepository: SecureKeyRepository): String {
        secureKeyRepository.initializeApiKeyIfNeeded()
        return secureKeyRepository.getApiKey() ?: ""
    }

    /**
     * Provides the OkHttpClient with authentication and headers.
     */
    @Provides
    @Singleton
    fun provideOkHttpClient(apiKey: String): OkHttpClient {
        return OkHttpClient.Builder()
            .addInterceptor { chain: Interceptor.Chain ->
                val request: Request = chain.request().newBuilder()
                    .addHeader("Authorization", "Bearer $apiKey")
                    .addHeader("Accept", "application/json")
                    .addHeader("Content-Type", "application/json")
                    .build()
                chain.proceed(request)
            }
            .build()
    }

    /**
     * Provides Moshi instance for JSON parsing.
     */
    @Provides
    @Singleton
    fun provideMoshi(): Moshi {
        return Moshi.Builder()
            .add(KotlinJsonAdapterFactory())
            .build()
    }

    /**
     * Provides Retrofit instance configured with Moshi converter and OkHttpClient.
     */
    @Provides
    @Singleton
    fun provideRetrofit(client: OkHttpClient, moshi: Moshi): Retrofit {
        return Retrofit.Builder()
            .baseUrl(BASE_URL)
            .client(client)
            .addConverterFactory(MoshiConverterFactory.create(moshi))
            .build()
    }

    /**
     * Provides the TranslationApiService implementation.
     */
    @Provides
    @Singleton
    fun provideTranslationApiService(retrofit: Retrofit): TranslationApiService {
        return retrofit.create(TranslationApiService::class.java)
    }
}
```

## Translation Flow

The current implementation follows this flow:

1. User inputs English text in the app
2. The app validates the input text
3. `TranslationRepository` is invoked with the input
4. `NetworkModule` checks network connectivity
5. If online, the request is sent to Omeife API
6. Response is parsed and returned as a domain model
7. UI displays the Yoruba translation to the user

## Error Handling

The application handles these API-related errors:

1. **Network Errors** - Connection issues or timeouts
2. **Authentication Errors** - Invalid API key or expired credentials
3. **Rate Limiting** - Exceeding API request quotas
4. **Service Unavailability** - API maintenance or downtime
5. **Translation Errors** - Issues with specific translation requests

Each error type triggers appropriate UI feedback and retry options.

## Current Implementation and Future Features

### Current Implementation
- Basic network request/response handling using Retrofit
- Error handling for network issues
- Retrofit provides some built-in optimizations:
  - Connection pooling (reuse of HTTP connections)
  - Automatic request/response serialization

### Upcoming Features

#### Caching Strategy (Planned)
- Local database storage for translations
- Offline access to previously translated content
- Room database integration

#### Performance Optimization (Planned)
- Request debouncing to prevent rapid-fire API calls during typing
- Batch processing for multiple translation requests
- Prefetching common phrases

#### Usage Monitoring (Planned)
- Request counter for tracking daily/monthly API calls
- Warning when approaching usage limits
- User-configurable limits

## Rate Limiting

Current Omeife API access:
- Currently FREE for all tiers (Basic, Developer, Premium)
- The app will implement exponential backoff when rate limits are encountered in a future update

## Further Resources

- [Omeife AI Documentation](https://documenter.getpostman.com/view/25285261/2sAYdmm8Hu)
- [About Omeife AI](https://omeife.ai/about-us-page)

## Troubleshooting

Common integration issues:

1. **"Invalid API Key" Error**
   - Verify key is correctly configured in local.properties
   - Ensure key has not expired in developer dashboard

2. **Timeout Errors**
   - Check your network connection
   - Verify API status at status.omeife.ai

3. **Empty Translation Results**
   - Ensure input text is not empty
   - Check that source language is properly specified

---

*If you need further assistance, please [open an issue](https://github.com/abgolor/building-with-omeifeAI-hackathon/issues) on our GitHub repository.*