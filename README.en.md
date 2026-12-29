[Profile home](https://github.com/DAWNCR0W) · [한국어](./README.ko.md) · **English** · [LinkedIn](https://www.linkedin.com/in/donghyeok-seo/) · [Hugging Face](https://huggingface.co/dawncr0w)

# Donghyeok Seo

**[Mobiligent](https://mobiligent.io/) AI Lab · Technical Lead** · November 2026 – present

My background is in iOS development. I’ve written routing software for travelers without a network connection and built apps that let market vendors print orders over Bluetooth.

These days I build tools that let AI agents edit documents and interact with apps. I also publish games for iPhone, iPad, and Mac as **ByteRove**.

## Open source

### [AFFiNE MCP Server](https://github.com/DAWNCR0W/affine-mcp-server)

I created and maintain a community MCP server for AFFiNE Cloud and self-hosted workspaces. AI assistants can search documents and databases, preview edits, and apply changes. I work with users to reproduce bugs and document fixes and verification steps in the [release notes](https://github.com/DAWNCR0W/affine-mcp-server/releases).

The package recorded [7,216 downloads on npm](https://api.npmjs.org/downloads/point/2026-11-28:2026-12-27/affine-mcp-server) from November 28 to December 27, 2026.

### [iOS Simulator MCP](https://github.com/DAWNCR0W/ios-simulator-mcp)

This Python server connects the macOS Accessibility API and `simctl`. An AI agent can inspect the UI hierarchy in the iOS Simulator, tap buttons, and enter text. It can also wait for a specific element and check its state, so tests can handle screens that take longer to load.

| Project | What I built |
| --- | --- |
| [SeaLegs](https://github.com/DAWNCR0W/SeaLegs) | A macOS overlay for games, built with Swift and Metal. It analyzes movement on the device to adjust how much it shades the edges of the screen. |
| [A11yKit](https://github.com/DAWNCR0W/A11yKit) | A Swift library that checks VoiceOver, Dynamic Type, and color contrast and generates accessibility reports. |
| [SwiftMicroInteractions](https://github.com/DAWNCR0W/SwiftMicroInteractions) | A Swift library for combining haptics, sound, and animation in response to actions such as tapping a button. |
| [TermGlide](https://github.com/DAWNCR0W/TermGlide) | A terminal browser written in Rust that displays pages rendered by Chrome or Chromium. |

## Apps and games

- **[BEAT FM](https://apps.apple.com/kr/app/beat-fm/id6846760130)** · iPhone and iPad — Time stops just before Bori, a cat DJ, goes live for the first time. Play through 34 tracks, then create and share your own rhythm charts.
- **[Tamadochi](https://apps.apple.com/kr/app/%ED%83%80%EB%A7%88%EB%8F%84%EC%B9%98/id6812174530?mt=12)** · macOS — A tiny pixel pet lives beside your Dock while you work. Feed it, clean its room, and watch it grow.
- **Poit** · iOS and Spring Boot — I built the iOS client and backend for an app that identifies food in meal photos and logs nutritional information for each item. [Android listing](https://play.google.com/store/apps/details?id=net.ifmain.poit.aos&hl=ko)

<details>
<summary>Earlier projects</summary>

- **Pixel World and [TimeMain](https://time.ifmain.net)** — Two Flask services I built and hosted, one for editing images and the other for checking a ticketing site’s server time.
- **QRReader and Note Now** — Android apps for opening links from QR codes and taking notes or drawing over other apps.
- **T-Messenger** — I led the team building a messenger for my school and wrote its networking module with Socket.IO.

</details>

## Local language models

For [CrowQwen](https://huggingface.co/dawncr0w), I fine-tuned Qwen3.5 4B for Korean and English conversations, coding, and tool use. I tested tool calls again after converting the model to MLX for Apple Silicon and GGUF for llama.cpp.

[Neural Weight Lab](https://github.com/DAWNCR0W/neural-weight-lab) lets you change a single weight and compare the model’s predictions. [dflasher](https://github.com/DAWNCR0W/dflasher) is an experimental tool for training and evaluating small draft models for speculative decoding.

## Previous roles

| Company and product | My work |
| --- | --- |
| HanbitN · [Hanbit+](https://apps.apple.com/kr/app/%ED%95%9C%EB%B9%9B/id6758975480) | As a senior software engineer, I launched HanbitN’s first mobile app with React Native and Expo. I set up app signing, EAS Build, and distribution to QA testers through Firebase App Distribution. |
| AIM | As Client Lead, I built investment and contract features for AIM Global in Flutter, established code review guidelines, and fixed crashes on [iOS](https://apps.apple.com/kr/app/%EC%83%81%EC%9C%84-1-%EC%9E%90%EC%82%B0%EA%B4%80%EB%A6%AC-aim/id1054938992) and [Android](https://play.google.com/store/apps/details?id=co.getaim.android). |
| STEALIEN · [AppSuit Premium](https://stealien.com/products/appsuit/premium) | I developed mobile security SDKs on the AppSuit iOS team. I built a shared C++ core for multiple operating systems and made it available to Objective-C and Swift apps. |
| WIJU · Noljang | I led iOS development and redesigned navigation between native and web screens in the shopping app. I built Swift apps for vendors, couriers, and market staff and added Bluetooth printing. |
| Onemoa System · SaveZone and OnemoaPoint | I built video rewards on iOS and Android, integrated sign-in and payments in Flutter, and added real-time alerts and automatic updates to an Electron order management app. |
| NUUA · [TripAI](https://play.google.com/store/apps/details?id=net.nuua.tripai) and [Korea Tour](https://apps.apple.com/us/app/korea-tour-offline-map-metro/id897942673) | I wrote an offline transit routing algorithm in Objective-C and added offline maps based on OpenStreetMap and multilingual support to travel apps for Korea and Japan. |

## Patents and awards

I co-invented a method for generating a virtual security keypad. It is patented in [South Korea (10-2587115)](https://patents.google.com/patent/KR102587115B1/en) and [Japan (7554422)](https://patents.google.com/patent/JP7554422B1/en).

- **Grand Prize, 2017 Smart Tourism App Development Competition** · Korea Tourism Organization President’s Award — I developed the Android app and its networking module for [newPication](https://www.newsis.com/view/NISX20171129_0000161849) with Team NIDEA.
- **Bronze, 3rd Global Innovator Festa Makerthon (2017)** · Daegu Digital Industry Promotion Agency Director’s Award — I worked on the Android app for an Azure-based emergency patient transport system.
- **Unity Korea Award, ABLETHON 2017** — My team developed a mobile app for people with visual impairments.

## Education and credentials

- **Bachelor’s degree in Computer Engineering** · Earned through Korea’s [Bachelor’s Degree Examination for Self-Education](https://bdes.nile.or.kr/nile/info/nInfo5_1.do) (BDES), administered by the National Institute for Lifelong Education.
- **Daegu Software Meister High School** · Software Development. I returned in 2019 to teach a guest class on Android development with Java and Kotlin.
- **Engineer Information Processing** · HRD Korea, June 2024
- **Getting Started with Google Kubernetes Engine** · Course completed in August 2019
