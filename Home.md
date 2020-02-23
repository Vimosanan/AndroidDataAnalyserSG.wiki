# Welcome to the AndroidDataAnalyserSG wiki!

This Application is built in Kotlin, with functionality of retrieving data from Singapore Mobile Data Usage website and displaying annual usage in a list.

This application built using the following,
* Dagger2 | Koin
* Retrofit2
* Room persistence library
* Kotlin-coroutine
* Espresso
* Mockito
* JUni4

Architecture used here was MVVM. This repo contains 3 remote branches named 
* master
* retrofit_caching
* koin_di

master branch uses the room persistence library to cache the data once retrieve from the remote. Saving to database is handled using a different Coroutine Job to make the process async with displaying the data to the UI.
All the data are posted to UI main thread using Live Data post value method. Dagger2 is used in the main branch for injecting dependencies and room-persistence library is used to cache the data.

If you switch to retrofit_cache branch and run the application. It will also run in offline mode without the room-persistence library. Room persistence library is fully removed in that branch and retrofit caching is used instead. Retrofit cache the data of same api calls. If you call the same api within 5 seconds it will retrieve cache data even in online mode. That can be modified. For the first time it will ask to connect to network connection to cache the data.

In the third branch koin_di , dagger2 implementation is fully removed and koin is implemented.

Thanks for reading my wiki.

Click the following link to see the data set. <a>https://data.gov.sg/dataset/mobile-data-usage</a>
