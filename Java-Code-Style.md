# 개요
이 문서는 이 프로젝트에 적용될 코드 스타일에 대한 설명입니다.
이 프로젝트의 코딩 스타일은 Google Java Style Guide 를 참고합니다.

# 코드 스타일 가이드
**원문**: [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)

**번역**: [[JAVA] Google Java Style Guide 요약 번역](https://velog.io/@ozragwort/rule-Google-Java-Style-Guide-%EC%9A%94%EC%95%BD-%EB%B2%88%EC%97%AD#71-%ED%8F%AC%EB%A7%B7%ED%8C%85-formatting)

<sub>번역 포스트와 원문이 동일한 버전인지는 확인되지 않았습니다.</sub>

## 원문의 코드 스타일과 다른 규칙
아직 없습니다.

## 번역 오류 및 누락 사항
발견하면 추가해주세요.

# auto formatting
**Intellij 기준입니다** [참고 문서](https://www.jetbrains.com/help/idea/code-style.html)
- Intellij 의 `EditorConfig` 플러그인은 프로젝트 별로 코드 스타일을 세팅할 수 있게 해줍니다. 이에 대한 내용은 [링크 참조](https://www.jetbrains.com/help/idea/editorconfig.html)
- 현재 프로젝트에도 해당 플러그인 + `.editorconfig` 파일에 의해 관리됩니다.
- 아래는 `.editorconfig` 의 설정대로 코드를 formatting 하는 방법입니다.

1. Intellij 의 EditorConfig 플러그인이 활성화되어 있는 지 확인
2. formatting 할 소스 파일을 엽니다
3. `ctrl`+`atl`+`L` 단축키를 통해 적용
4. 일부 설정 (줄바꿈 등) 은 단축키를 두 번 눌러야 적용됩니다. (IDE 에서 이에 대한 메시지를 보여줍니다)