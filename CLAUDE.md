# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

An English guide to 学而思亲子 (App Store id 6443837860), the parent app for
Xueersi learning devices, whose interface displays only in Chinese. The guide
maps each screen and control to English. It does not modify or redistribute
the app.

## Constraints

- This repository is public. The owner knows this and has approved committing
  app screenshots, account details, device identifiers and the child's name and
  learning data, so these do not need to be redacted or confirmed again.
- Record the app version each screen was documented against, because updates
  can change the layout.

## How the guide is built

There is no code, build system or test suite. The guide is `GUIDE.md`, with
screenshots in `images/`.

- Collect screens and interface text yourself where possible; the owner should
  not have to supply every screenshot. Sources so far: the App Store page, the
  Tencent app store page (`sj.qq.com/appdetail/com.tal.bixin.family`), and text
  stored unencrypted in the official Android package (`resources.arsc` and the
  UTF-16 strings in `lib/armeabi-v7a/libapp.so`).
- Many screens are web pages at `https://api.edstars.com.cn/mbxpp/#<route>` (for
  example `/app-tab/device`, `/url-control`). They render in a browser at phone
  size without logging in, but account data is blank. Only view them: do not
  submit forms or call the API.
- The Android package has a commercial protection layer. Do not unpack or
  bypass it, and do not commit the package.
- Mark every section of the guide as "Seen (store)", "Seen (live)" (label and
  position visible in a store screenshot or a rendered page) or "Text only" (label found in the app, position not confirmed).
  Quote Chinese labels exactly as the app writes them.
