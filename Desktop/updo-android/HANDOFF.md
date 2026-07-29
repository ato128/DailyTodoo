# Updo Android — Devir Notu (masaüstü makinede devam için)

Bu repo, Updo iOS uygulamasının native Android portu (Kotlin + Jetpack Compose).
iOS ekranları SIRAYLA birebir port ediliyor. Kalite çıtası iOS ile aynı.

## Şu ana kadar bitenler (hepsi bu repo'da, main dalında)
- ✅ Onboarding: welcome + scripted AI kurulum + 5 sütun showcase
- ✅ Home: AI-first hero + kavisli timeline + gerçek Updo AI sohbeti (/v1/ai/coach)
- ✅ Hafta: gün şeridi + hero + mini timeline + etkinlik/görev listeleri
- ⏳ SIRADAKİ: Crew (Sosyal) tab — TAM sürüm (arkadaşlar + crew listesi + sohbet
  + focus odaları, gerçek backend). Sonra: Focus → Profil/Insights → widget'lar.

## Build kurulumu (bu makinede tekrar kurulacak)
- Android Studio (JDK 21 gömülü), Android SDK 37 (platform 37 + cmdline-tools)
- Gradle 9.6.1, AGP 9.3.1, Kotlin 2.4.10, Compose BOM 2026.06.01
- compileSdk 37, minSdk 26, package com.atakan.updo
- ⚠️ AGP 9'da Kotlin GÖMÜLÜ: kotlin.android plugin'i UYGULANMAZ, sadece kotlin.plugin.compose
- Build: JAVA_HOME=<Android Studio jbr yolu> ./gradlew :app:assembleDebug
- OkHttp 5 çift asset: app/build.gradle.kts packaging pickFirsts assets/PublicSuffixDatabase.list (ekli). "already contains entry" → ./gradlew clean

## Backend
- Railway: github.com/ato128/updo-chat-backend (FCM push işi commit'li)
- iOS repo (port referansı): github.com/ato128/origin2.git — Crew vb. portlarken
  iOS Swift kaynağını buradan oku (FriendChatView/CrewHomeView/FriendStore büyük).

## Test hesabı
- atakanya12+android@gmail.com / updoandroid1 (email doğrulaması Gmail'de linke tıklanmalı)

## Devam etmek için
Bu repo klasöründe `claude` çalıştır, "Updo Android portuna devam, Crew tab'ı — HANDOFF.md'yi ve iOS CrewView'i oku" de.
Detaylı durum + gotcha'lar Claude hafızasında (project_android_plan.md); bu makinede yoksa bu dosya yeterli özet.
