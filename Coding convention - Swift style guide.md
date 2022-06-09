# 코딩 컨벤션 :: Swift Style Guide

**코딘 컨벤션 : 읽고 관리하기 쉬운 코드를 작성하기 위한 코딩 스타일 작성 표준.**

[[개념] 코딩 컨벤션이란?](https://developer-doreen.tistory.com/38)

**박준경님 코딩컨벤션 참고 링크**

[](https://google.github.io/swift/)


# **Swift Style Guide** 목차

## 소스 파일 기본 사항
### [파일 이름](https://google.github.io/swift/#file-names)
### [파일 인코딩](https://google.github.io/swift/#file-encoding)
### [공백 문자](https://google.github.io/swift/#whitespace-characters)
### [특수 Escape Sequences](https://google.github.io/swift/#special-escape-sequences)
### [보이지 않는 문자 및 수정자](https://google.github.io/swift/#invisible-characters-and-modifiers)
### [문자열 리터럴](https://google.github.io/swift/#string-literals)

## 소스 파일 구조
### [파일 주석](https://google.github.io/swift/#file-comments)
### [Import Statements](https://google.github.io/swift/#import-statements)
### [유형, 변수 및 함수 선언](https://google.github.io/swift/#type-variable-and-function-declarations)
### [오버로드된 선언](https://google.github.io/swift/#overloaded-declarations)
### [확장자](https://google.github.io/swift/#extensions)

## 일반 서식
### [열 제한](https://google.github.io/swift/#column-limit)
### [중괄호(brace)](https://google.github.io/swift/#braces)
### [세미콜론](https://google.github.io/swift/#semicolons)
### [한 줄에 하나의 명령문](https://google.github.io/swift/#one-statement-per-line)

### 줄바꿈
- [함수 선언](https://google.github.io/swift/#function-declarations)
- [타입 및 확장 선언](https://google.github.io/swift/#type-and-extension-declarations)
- [함수 호출](https://google.github.io/swift/#function-calls)
- [제어흐름문](https://google.github.io/swift/#control-flow-statements)
- [기타 표현](https://google.github.io/swift/#other-expressions)
- [가로 공백](https://google.github.io/swift/#horizontal-whitespace)
- [수평 정렬](https://google.github.io/swift/#horizontal-alignment)
- [세로 공백](https://google.github.io/swift/#vertical-whitespace)
- [소괄호(parentheses)](https://google.github.io/swift/#parentheses)

## [특정 구문 형식 지정](https://google.github.io/swift/#formatting-specific-constructs)
### [Non-Documentation Comments](https://google.github.io/swift/#non-documentation-comments)
### [Properties](https://google.github.io/swift/#properties)
### [Switch Statements](https://google.github.io/swift/#switch-statements)
### [Enum Cases](https://google.github.io/swift/#enum-cases)
### [Trailing Closures](https://google.github.io/swift/#trailing-closures)
### [Trailing Commas](https://google.github.io/swift/#trailing-commas)
### [Numeric Literals](https://google.github.io/swift/#numeric-literals)
### [Attributes](https://google.github.io/swift/#attributes)

## [네이밍](https://google.github.io/swift/#naming)
### [Apple’s API Style Guidelines](https://google.github.io/swift/#apples-api-style-guidelines)
### [Naming Conventions Are Not Access Control](https://google.github.io/swift/#naming-conventions-are-not-access-control)
### [Identifiers](https://google.github.io/swift/#identifiers)
### [Initializers](https://google.github.io/swift/#initializers)
### [Static and Class Properties](https://google.github.io/swift/#static-and-class-properties)
### [Global Constants](https://google.github.io/swift/#global-constants)
### [Delegate Methods](https://google.github.io/swift/#delegate-methods)

## [프로그래밍 실습](https://google.github.io/swift/#programming-practices)
### [Compiler Warnings](https://google.github.io/swift/#compiler-warnings)
### [Initializers](https://google.github.io/swift/#initializers-1)
### [Properties](https://google.github.io/swift/#properties-1)
### [Types with Shorthand Names](https://google.github.io/swift/#types-with-shorthand-names)
### [Optional Types](https://google.github.io/swift/#optional-types)
### [Error Types](https://google.github.io/swift/#error-types)
### [Force Unwrapping and Force Casts](https://google.github.io/swift/#force-unwrapping-and-force-casts)
### [Implicitly Unwrapped Optionals](https://google.github.io/swift/#implicitly-unwrapped-optionals)
### [Access Levels](https://google.github.io/swift/#access-levels)
### [Nesting and Namespacing](https://google.github.io/swift/#nesting-and-namespacing)
### `[guard`s for Early Exits](https://google.github.io/swift/#guards-for-early-exits)
### `[for``where` Loops](https://google.github.io/swift/#for-where-loops)
### `[fallthrough` in `switch` Statements](https://google.github.io/swift/#fallthrough-in-switch-statements)
### [Pattern Matching](https://google.github.io/swift/#pattern-matching)
### [Tuple Patterns](https://google.github.io/swift/#tuple-patterns)
### [Numeric and String Literals](https://google.github.io/swift/#numeric-and-string-literals)
### [Playground Literals](https://google.github.io/swift/#playground-literals)
### [Trapping vs. Overflowing Arithmetic](https://google.github.io/swift/#trapping-vs-overflowing-arithmetic)
### [Defining New Operators](https://google.github.io/swift/#defining-new-operators)
### [Overloading Existing Operators](https://google.github.io/swift/#overloading-existing-operators)

## [문서 주석](https://google.github.io/swift/#documentation-comments)
### [일반 형식](https://google.github.io/swift/#general-format)
### [단일 문장 요약](https://google.github.io/swift/#single-sentence-summary)
### [매개변수, 반환 및 throw 태그](https://google.github.io/swift/#parameter-returns-and-throws-tags)
### [Apple의 Markup 형식](https://google.github.io/swift/#apples-markup-format)
### [문서화 위치](https://google.github.io/swift/#where-to-document)

[소스 파일 기본 사항](https://www.notion.so/1af4d90aa2254982bce02b04870c9f13)

[소스 파일 구조](https://www.notion.so/9d63624ddc284c398e936c23991449af)

[일반 서식](https://www.notion.so/2801ee3dc4254fe6b7ae42570ca12b14)

[[특정 구문 형식 지정](https://google.github.io/swift/#formatting-specific-constructs)](https://www.notion.so/ff31dc80cbde4e0ba6a23a0246921c9d)

[[네이밍](https://google.github.io/swift/#naming)](https://www.notion.so/f3b26ae81d4f43a38b747977fccd2d5d)

[[프로그래밍 실습](https://google.github.io/swift/#programming-practices)](https://www.notion.so/8d4cd37daada4100ba1101a726f76df1)

[[문서 주석](https://google.github.io/swift/#documentation-comments)](https://www.notion.so/32cb97e58a06440cb5fb61264a8b6e02)