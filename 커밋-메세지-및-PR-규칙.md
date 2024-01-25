| 아이콘 | 코드 | 설명 | 원문 |
| --- | --- | --- | --- |
| 🎉 | ":tada:" | 프로젝트 시작 | Begin a project |
| ✨ | ":sparkles:" | 새 기능 | Introduce new features |
| ⚡️ | ":zap:" | 성능 개선 | Improve performance |
| 📝 | ":memo:" | 문서 추가/문서 수정 | Add or update documentation |
| 🔥 | ":fire:" | 코드/파일 삭제 | Remove code or files |
| 🐛 | ":bug:" | 버그 수정 | Fix a bug |
| ♻️ | ":recycle:" | 코드 리팩토링 | Refactor code |
| ➕ | ":heavy_plus_sign:" | 의존성 추가 | Add a dependency |
| ➖ | ":heavy_minus_sign:" | 의존성 제거 | Remove a dependency |
| 🔀  | ":twisted_rightwards_arrows:" | 브랜치 합병 | Merge branches |
| 🙈 | ":see_no_evil:" | .gitignore 추가/수정 | Add or update a .gitignore file |
| 🚚 | ":truck:" | 리소스 이동, 이름 변경 | Move or rename resources |

# Commit

## general

기본적으로 **Summary**는 브랜치에 할당 된 이슈를 따릅니다.

**Description**은 Summary로 모든 변경을 표현 할 수 없는 경우 사용합니다.
Summary로 commit 내용을 표현 가능한 경우 Description은 **생략**이 가능합니다.

```bash
{아이콘} :: {커밋 내용}
{상세 내용}
```

*다음과 같은 형태가 되어야 함*

<img width="1462" alt="11" src="https://github.com/MaeumgaGym/MaeumGaGym_Backend/assets/101314072/655ce288-20e0-4704-a268-d59e6ab2302c">

<span style="color: red">안좋은 예시</span>

<img width="1377" alt="10" src="https://github.com/MaeumgaGym/MaeumGaGym_Backend/assets/101314072/eb80c464-0ef2-4d26-8203-2b28eddac7ca">

~~*히히 발싸?*~~ 

<img width="1450" alt="9" src="https://github.com/MaeumgaGym/MaeumGaGym_Backend/assets/101314072/1d54d342-4b81-40b9-926f-ad82a40dfec6">

~~*500이 무슨 의미지?*~~

## merge feature → develop

**Summary**는 머지하는 브랜치들과 방향을 명시해야 하며

**Description**은 Issue와 관련된 내용, 변경 사항을 담습니다.

```bash
🔀 :: {issue이름} -> develop
{PR 이름}
```

<img width="1290" alt="8" src="https://github.com/MaeumgaGym/MaeumGaGym_Backend/assets/101314072/32e82baa-4eb7-45b3-8d91-2e3faf0c705f">

<span style="color: red">안좋은 예시</span>

<img width="999" alt="7" src="https://github.com/MaeumgaGym/MaeumGaGym_Backend/assets/101314072/13d357f8-67c6-432e-b171-1a08953901d1">

## merge develop → main

**Summary**는 버전과 태그를 명시합니다. (태그는 생략할 수 있습니다)

**Description**은 버전 업하면서 변경된 내용을 작성합니다.

```bash
🚀 :: Version {릴리즈 버전}.{작은 배포 단위}.{전 버전 + 1} {태그}
{변경 내용 간단히(ex: ~~API 개발, ~~기능 추가, ~~변경)}
```

<img width="1283" alt="6" src="https://github.com/MaeumgaGym/MaeumGaGym_Backend/assets/101314072/9dc823c5-d407-4f3a-b4d0-a38ddac64e3c">

<span style="color: red">안좋은 예시</span>

<img width="1245" alt="5" src="https://github.com/MaeumgaGym/MaeumGaGym_Backend/assets/101314072/6020440b-f90f-4ba3-9f5a-df2246c6adc0">

# Pull Request

## feature → develop

**Summary**는 머지하는 브랜치들과 방향을 명시해야 하며

**Description**은 Issue와 관련된 내용, 변경 사항을 담습니다.

```bash
{아이콘} :: {이슈 내용}
{PR안에 포함된 내용 요약}
```

<img width="1257" alt="4" src="https://github.com/MaeumgaGym/MaeumGaGym_Backend/assets/101314072/79ff0f94-ade8-4524-a1e0-b0b123bb0b41">

<span style="color: red">안좋은 예시</span>

<img width="1239" alt="3" src="https://github.com/MaeumgaGym/MaeumGaGym_Backend/assets/101314072/ecdf8612-3335-4b26-a178-bedcd6edae9c">

~~*🔀를 왜 여기에? 커밋 내용은?*~~

## develop → main

**Summary**는 버전과 태그를 명시합니다. (태그는 생략할 수 있습니다)

**Description**은 버전 업하면서 변경된 내용을 작성합니다.

```bash
🚀 :: {릴리즈 버전}.{작은 배포 단위}.{전 버전 + 1} {태그}
{변경 내용 간단히(ex: ~~API 개발, ~~기능 추가, ~~변경)}
```

<img width="1253" alt="2" src="https://github.com/MaeumgaGym/MaeumGaGym_Backend/assets/101314072/a8d5ebad-3a52-478b-95a2-8239f05572b4">

<span style="color: red">안좋은 예시</span>
<img width="1244" alt="1" src="https://github.com/MaeumgaGym/MaeumGaGym_Backend/assets/101314072/83e8b644-d62f-48d8-9a12-8806af3a8bfc">

내용 ㅇㄷ? 라벨 ㅇㄷ? Version?
