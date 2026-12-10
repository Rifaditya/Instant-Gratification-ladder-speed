🌐 **Languages**: [[🇺🇸 English|Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

# 🛠️ 개발자 설정 및 빌드 (MC 26.1)

> 📌 **저장소 소스 고지사항**: 본 위키 문서는 **저장소 내의 현재 소스 코드 상태**를 반영하며, CurseForge 및 Modrinth의 공개 릴리스 이전의 최신 커밋 또는 개발 중인 기능이 포함될 수 있습니다.

This document provides exact toolchain requirements and build commands for compiling the **Minecraft 26.1** target of Ladder Speed.

---

## 💻 개발 환경 필수 구성 요소

| Tool | Specification |
| :--- | :--- |
| **Target Minecraft** | `26.1` |
| **Java JDK** | JDK 25 |
| **Gradle** | 9.3+ |
| **Fabric Loader** | `>=0.16.9` |
| **DasikLibrary** | `1.6.9+build.14 (*)` |

---

## 🔨 소스 코드 컴파일 빌드

```bash
./gradlew build --no-daemon
```

### Target Output
The build produces the finalized production JAR:
`build/libs/ladder-speed-1.0.0+26.1.jar`

---

## 🧪 테스트 및 실행

Launch an isolated Fabric development client:
```bash
./gradlew runClient
```

---

## 📜 작성자 및 라이선스

- **Author & Creator**: Dasik (Rifaditya)
- **License**: [Dasik Source-on-Request License (DSRL v1.0)](https://rifaditya.github.io/DSRL/license.html)
- **Project Collection**: Instant Gratification Collection
- **Repository**: [GitHub Source](https://github.com/Rifaditya/Instant-Gratification-ladder-speed)

> 📌 **저장소 소스 고지사항**: 본 위키 문서는 **저장소 내의 현재 소스 코드 상태**를 반영하며, CurseForge 및 Modrinth의 공개 릴리스 이전의 최신 커밋 또는 개발 중인 기능이 포함될 수 있습니다.
