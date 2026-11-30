---
layout: post
title: "아이폰에서 이름이 같은 파일, 지우기 전에 확인하는 법"
date: 2026-11-30 11:55:00 +0900
categories: iOS
permalink: /dupcleaner/same-name-files/
---

다운로드한 PDF를 메일에서도 저장하고, 나중에 다른 폴더에도 복사해 둡니다. 정리할 때 두 파일의 이름이 같아도 하나를 지워도 될지 바로 알 수는 없어요. 이름은 그대로인데 내용만 바뀐 파일일 수도 있으니까요.

## 같은 이름, 같은 크기, 다른 내용

예시 파일 세 개에 모두 `brief.txt`라는 이름을 붙이고, 크기도 20바이트로 맞췄습니다. [DupCleaner](/dupcleaner/)의 검사 엔진으로 비교했더니 A와 B만 같았고 C는 달랐습니다. 이 예시에서는 아무 파일도 지우지 않았습니다.

## 내 폴더에서 확인하려면

1. 아이폰이나 아이패드에서 DupCleaner를 열고, 파일 선택기에서 확인하려는 폴더를 고릅니다.
2. 중복 검사 결과에서 사본의 경로와 미리보기를 확인합니다. 어디에 남길지 결정하기 전에는 지우지 않아도 됩니다.
3. 정리하기로 했다면 마지막 확인 화면에서 삭제 대상과 보관할 사본을 다시 봅니다.

앱은 기기 전체를 훑는 대신 내가 선택한 폴더만 확인합니다. iCloud에만 있는 파일은 내용 비교를 위해 다운로드가 필요할 수 있고, 파일의 복구 가능 여부는 저장 위치에 따라 다릅니다.

저희가 만든 앱입니다. [App Store에서 DupCleaner 보기](https://apps.apple.com/app/apple-store/id6755908086?pt=118441485&ct=github-pages-use-cases&mt=8) · [앱과 지원 안내](/dupcleaner/)

## English: Same file name doesn't mean same file

Three sample files shared the name `brief.txt` and the same size. Our file comparison engine matched only two. If you have copies scattered across folders, pick the folder you want to scan, then review each match and its location before deleting anything. Nothing was deleted in our sample.

[View DupCleaner on the App Store](https://apps.apple.com/app/apple-store/id6755908086?pt=118441485&ct=github-pages-use-cases&mt=8)
