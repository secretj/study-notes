---
title: "11. 공통 함수를 한 패키지에 모아 두고 모든 파일에서 import해도 될까? init은 언제 돌지?"
date: 2026-11-26
tags: ["Go"]
---

# 11. 공통 함수를 한 패키지에 모아 두고 모든 파일에서 import해도 될까? init은 언제 돌지?

**Go 학습 · 11**

PHP에서는 `require 'util.php'`처럼 파일을 골라 불러오고, 자주 쓰는 함수는 미리 로드해 두기도 했어요. Go로 오면 파일 단위로 불러올 수가 없고, import도 파일마다 다시 적어야 해서 처음엔 낯설어요. 이 글에서는 패키지와 파일의 관계, 공통 패키지를 모두가 import할 때 메모리가 어떻게 되는지, `init()`이 언제 돌고 저장소마다 필요한 것만 돌게 하려면 어떻게 하는지를 직접 돌려서 확인해요. 예제는 Go 1.26.2(darwin/arm64)로 돌렸어요.

| 항목 | 내용 |
|---|---|
| 궁금했던 것 | 파일 하나만 import할 수 없어? import는 한 번만 하면 안 돼? 공통 함수를 모두 import하면 메모리를 많이 써? init은 뭐고, 저장소마다 필요한 것만 init할 수 있어? |
| 한 줄 답 | import 단위는 폴더(패키지)이고, import는 파일마다 적어요. 코드는 바이너리에 한 벌만 들어가서 메모리 걱정은 없어요. `init()`은 import된 패키지마다 `main()` 전에 한 번 돌아요. 필요한 것만 돌게 하려면 import할 하위 패키지를 나눠요. |
| 정리한 날 | 2026-11-26 |
| 같이 볼 글 | Go 학습 내용 · [09. Effective Go와 스타일 가이드](09-스타일-가이드.md) · [10. 테스트 파일 위치](10-테스트-파일-위치.md) · [12. 변수 생명주기와 레이어 의존성](12-변수-생명주기-레이어.md) |

## 01. 한 줄 답: 한 집 식구는 이름만 부르고, 다른 집은 주소가 필요해요

폴더 하나가 집 한 채라고 생각하면 쉬워요. 같은 집(폴더)에 사는 파일끼리는 import 없이 서로 이름만 불러요. 다른 집(다른 폴더)의 함수를 부르려면 그 집 주소(import 경로)를 파일마다 적어요. 집 안의 방(파일)만 따로 주소를 줄 수는 없어요.

> 📌 import 단위\
> **폴더**\
> 파일 하나만 import할 수 없어요. 경로는 모듈 경로 + 폴더예요.

> 📌 메모리\
> **한 벌**\
> 100곳에서 import해도 코드는 하나예요. 안 쓰는 함수는 빌드에서 빠져요.

> 📌 init()\
> **main 전에 한 번**\
> import된 패키지마다 자동으로 돌아요. 골라 돌리려면 하위 패키지를 나눠요.

## 02. 폴더 하나가 패키지 하나예요

작은 예제로 확인해요. `main.go`와 `util.go`는 같은 폴더, `quota/` 안의 두 파일은 다른 폴더예요.

```go
demo/
├── main.go       package main   greet() 는 import 없이, quota.Remain() 은 import 해서 불러요
├── util.go       package main   greet() 를 정의해요
└── quota/
    ├── quota.go  package quota  Remain() 이 limit() 을 import 없이 불러요
    └── limit.go  package quota  limit() 은 소문자라 quota 밖에서는 안 보여요
```

`main.go`는 같은 폴더의 `greet`를 그냥 부르고, 다른 폴더의 `Remain`만 import해요.

```go
// main.go
package main

import (
	"fmt"

	"example.com/demo/quota"
)

func main() {
	fmt.Println(greet("jin"))       // 같은 디렉터리의 util.go 에 있는 함수, import 없음
	fmt.Println(quota.Remain(1000)) // 다른 디렉터리(패키지)는 import 해서 씀
}
```

```bash
$ go run .
hi jin
24
```

파일 경로로 import하면 Go는 그걸 폴더 이름으로 읽고 못 찾아요.

```bash
$ go build .
bad.go:3:8: no required module provides package example.com/demo/quota/quota.go; to add it:   ← 파일은 import 대상이 아니에요
	go get example.com/demo/quota/quota.go
```

한 폴더에 패키지 이름을 둘 쓸 수도 없어요. `limit.go`만 `package other`로 바꿔 봤어요.

```bash
$ go run .
main.go:6:2: found packages other (limit.go) and quota (quota.go) in .../pkgdemo/quota   ← 한 폴더에는 패키지 하나
```

## 03. import는 파일마다 적어요

그럼 한 파일에서 import해 두면 같은 패키지의 다른 파일도 쓸 수 있을까요? `main.go`가 이미 `resource`를 import하고 있는 상태에서, 같은 `package main`에 `extra.go`를 만들고 import 없이 불러 봤어요.

```go
// extra.go
package main

func extra() string { return resource.URL("extra.png") }
```

```bash
$ go build .
./extra.go:3:30: undefined: resource   ← main.go 의 import 는 main.go 안에서만 통해요
```

함수와 변수는 패키지 전체에서 보이지만, import는 그걸 적은 파일 안에서만 통해요. 실무에서는 사람이 import 줄을 관리하지 않아요. VS Code·GoLand의 Go 확장(gopls, goimports)이 저장할 때 필요한 import를 넣고 안 쓰는 import는 지워요. Go는 안 쓰는 import가 있으면 컴파일 에러를 내서 자동 정리가 거의 필수예요.

`import . "example.com/demo/resource"`(dot import)를 쓰면 `URL()`처럼 접두어 없이 부를 수 있지만, 이것도 파일마다 적어야 해요. 어느 패키지 함수인지 안 보여서 스타일 가이드가 쓰지 말라고 해요.

## 04. 공통 패키지를 모두 import하면 메모리는?

공통 패키지 `resource`를 `mail`, `arc`, `main` 세 곳에서 import하게 만들었어요. `resource`에는 패키지 변수 하나, 쓰는 함수 `URL`, 아무도 안 쓰는 함수 `Unused`가 있어요.

```go
// resource/resource.go
package resource

import "fmt"

var baseURL = load()

func load() string {
	fmt.Println("resource: load() 실행")
	return "https://cdn.example.com"
}

func URL(path string) string { return baseURL + "/" + path }

func Unused(path string) string { return "never-called-" + path }
```

실행하고, 바이너리에 어떤 이름이 들어갔는지 `go tool nm`으로 봤어요. 작은 함수는 부르는 자리에 본문이 복사되는 인라인 때문에 이름이 안 보여서, `-gcflags=-l`로 인라인을 끄고 빌드했어요.

```bash
$ ./app
resource: load() 실행   ← 세 곳에서 import했는데 한 번만 돌았어요
https://cdn.example.com/mail.png
https://cdn.example.com/arc.png
https://cdn.example.com/main.png
$ go build -gcflags=-l -o app-noinline . && go tool nm app-noinline | grep 'memdemo/resource\.'
10017c560 D example.com/memdemo/resource..inittask
10009f5b0 T example.com/memdemo/resource.URL       ← 함수 코드는 하나
1001864e0 B example.com/memdemo/resource.baseURL   ← 변수도 하나
10009f510 T example.com/memdemo/resource.init
                                                   ← Unused 는 링커가 지웠어요
```

import는 "이 이름을 쓰겠다"는 표시라서 여러 번 해도 코드가 늘지 않아요. 메모리를 계속 차지하는 건 함수가 아니라 패키지 변수예요. 큰 map을 패키지 변수로 미리 채워 두면 그 패키지를 import한 프로그램은 쓰든 안 쓰든 시작부터 끝까지 그 메모리를 들고 있어요.

## 05. init()은 언제 도나

`init()`은 이름이 정확히 `init`이고 인자·반환값이 없는 특별한 함수예요. 누가 부르지 않아도 `main()` 전에 자동으로 돌아요. 순서를 보려고 `remote` 패키지와 `main`에 각각 출력을 넣었어요.

```go
// remote/remote.go
package remote

import "fmt"

var baseURL = load()

func load() string {
	fmt.Println("1. remote: 패키지 변수 초기화")
	return "https://auth.example.com"
}

func init() {
	fmt.Println("2. remote: init() 실행")
}

func URL(name string) string { return baseURL + "/" + name }
```

```bash
$ go run .
1. remote: 패키지 변수 초기화   ← import한 패키지가 먼저
2. remote: init() 실행          ← 그 패키지의 변수 다음에 init
3. main: init() 실행
4. main() 시작
   https://auth.example.com/member
```

규칙은 세 줄로 정리돼요.

1. import된 패키지부터 초기화해요. 의존받는 쪽이 먼저예요.
1. 한 패키지 안에서는 패키지 변수를 다 채운 뒤 `init()`을 돌려요.
1. 여러 곳에서 import해도 패키지마다 한 번만 돌아요.

`init()`은 직접 부를 수 없어요. 코드에서 `init()`을 호출하면 `undefined: init` 에러가 나요. 대문자 `Init()`은 이름만 비슷한 평범한 함수예요.

## 06. 저장소마다 필요한 것만 init하기

예를 들어 mail 소스는 SQLite만, member 소스는 MySQL 계열만 필요하다고 해 봐요. `init()` 자체에는 "이 저장소에서만 돌아라" 같은 조건을 걸 수 없어요. 대신 드라이버마다 하위 패키지를 두고, 각 저장소가 필요한 하위 패키지만 import하게 해요.

```
common/sqldb/
├── sqldb.go             Register, Open
├── mysqldb/mysqldb.go   init() 에서 Register("mysql")
└── sqlitedb/sqlitedb.go init() 에서 Register("sqlite")
cmd/mail/main.go         sqlitedb 만 import
cmd/member/main.go       mysqldb 만 import
```

```go
// sqldb/sqlitedb/sqlitedb.go
package sqlitedb

import "example.com/common/sqldb"

func init() { sqldb.Register("sqlite") }

func Open(path string) error { return sqldb.Open("sqlite", path) }
```

member는 고객사 A와 B가 접속 주소만 다르다고 보고, `main()`에서 설정(여기서는 환경 변수 `SITE`)을 읽어 골라요.

```go
// cmd/member/main.go
func main() {
	site := os.Getenv("SITE") // 실제로는 설정 파일에서 읽어요
	addr := map[string]string{"a": "10.0.0.1:3306", "b": "10.9.0.1:3306"}[site]
	fmt.Println("  main: member 시작, SITE =", site)
	_ = mysqldb.Open(addr) // MySQL 이든 MariaDB 든 같은 드라이버
}
```

```
[mail]
  init: 드라이버 등록 sqlite   ← mysql init 은 안 돌았어요
  main: mail 시작
  open: sqlite /data/mail.db
[member SITE=a]
  init: 드라이버 등록 mysql    ← sqlite init 은 안 돌았어요
  main: member 시작, SITE = a
  open: mysql 10.0.0.1:3306
[member SITE=b]
  init: 드라이버 등록 mysql
  main: member 시작, SITE = b
  open: mysql 10.9.0.1:3306   ← 같은 바이너리, 주소만 달라요
```

MariaDB는 MySQL 프로토콜을 그대로 써서 Go에서는 같은 드라이버로 둘 다 붙어요. 그래서 고객사 차이는 설정으로만 남겨요.

| 고르는 방법 | 정해지는 때 | 어울리는 경우 |
|---|---|---|
| 하위 패키지를 골라 import | 빌드 | 저장소마다 쓰는 DB가 다를 때(mail, member) |
| `main()`에서 설정으로 분기 | 실행 | 같은 프로그램이 고객사마다 다르게 붙을 때(고객사 A, B) |
| 빌드 태그 `//go:build siteb` | 빌드 | 고객사마다 코드가 아예 다를 때. 바이너리가 고객사 수만큼 생겨서 웬만하면 피해요 |

`import _ "github.com/go-sql-driver/mysql"`처럼 이름 자리에 `_`를 쓰는 import도 자주 보여요. 함수는 하나도 안 쓰고 그 패키지의 `init()`만 돌려서 드라이버를 등록하겠다는 뜻이에요.

## 07. PHP랑 비교

| 항목 | PHP | Go |
|---|---|---|
| 불러오는 단위 | 파일(`require`) 또는 클래스(PSR-4 autoload) | 폴더(패키지) |
| 같은 폴더의 다른 파일 | `require`하거나 autoload가 찾아 줘요 | 아무것도 안 써도 보여요 |
| 다른 폴더 | `use App\Util\Resource;`를 파일마다 | `import "example.com/demo/resource"`를 파일마다 |
| 어디서나 부르는 함수 | Laravel `asset()` 같은 전역 helper | 없어요. 항상 `resource.URL()`처럼 패키지 이름을 붙여요 |
| 공개 범위 | `public`·`private`를 클래스 단위로 | 이름 첫 글자. 대문자면 패키지 밖에 공개 |
| 미리 로드 | 요청마다 파일을 해석해서 opcache·preload가 의미 있어요 | 프로세스가 뜰 때 모든 코드가 이미 들어와 있어요 |
| 불러올 때 바로 도는 코드 | `require`한 파일의 최상위 코드, 요청마다 | 패키지 변수 초기화와 `init()`, 프로세스 시작 때 한 번 |

## 08. 조심할 것

- **`util`, `common` 같은 패키지 이름은 피해요.** 호출부에 패키지 이름이 붙어서 `util.GetResourceURL()`보다 `resource.URL()`이 잘 읽혀요. 하는 일 하나에 패키지 하나로 나눠요.
- **import한 패키지의 의존성은 통째로 따라와요.** 함수는 링커가 골라내지만, 패키지가 import하는 외부 라이브러리와 `init()`은 함께 들어와요. 무거운 의존성은 하위 패키지로 떼 둬요.
- **`init()`에서 파일·네트워크·설정 읽기를 하지 않아요.** `init()`은 에러를 돌려줄 수 없어서 실패하면 `panic`밖에 없어요. 테스트나 짧은 명령을 돌릴 때도 매번 실행돼요. 이런 일은 `main()`에서 부르는 `Init()` 같은 일반 함수로 둬요.
- **모두가 import하는 패키지는 다른 내부 패키지를 import하지 않아요.** 맨 아래층에 있어야 순환 import가 안 생겨요.
- **모두가 쓰는 함수의 시그니처를 바꾸면 모든 저장소가 깨져요.** 지울 함수에는 `// Deprecated:`를 먼저 달고, 쓰는 곳이 없어진 뒤에 지워요.

## 09. 스스로 확인해 보기

#### 1. 공통 패키지 `text`에 함수가 30개 있고, 서비스는 그중 `FormatBytes` 하나만 써요. 서비스 바이너리에는 몇 개가 들어갈까?

<details>
<summary>답 보기</summary>

`FormatBytes`와 그 함수가 부르는 함수들만 들어가요. 나머지는 링커가 지워요. 다만 `text`의 패키지 변수와 `init()`은 쓰는 함수 수와 상관없이 들어가고 실행돼요.

</details>

#### 2. `remote` 패키지가 `init()`에서 디스커버리 서버를 호출해 캐시를 채우게 바꿨어요. `go test ./...`가 갑자기 느려지고 네트워크 없는 CI에서 실패해요. 왜 그럴까?

<details>
<summary>답 보기</summary>

`remote`를 import한 모든 패키지의 테스트 바이너리가 시작할 때 `init()`을 돌려요. 테스트가 디스커버리를 안 써도 호출이 나가요. 호출은 `main()`에서 부르는 `remote.Init()`으로 옮겨요.

</details>

#### 3. 고객사 한 곳만 MariaDB 버전이 낮아서 쿼리 하나를 다르게 써야 해요. 빌드 태그와 설정 분기 중 무엇을 쓸까?

<details>
<summary>답 보기</summary>

설정 분기예요. 드라이버는 같고 쿼리 하나만 다르니, 설정에서 DB 종류나 버전을 읽어 `main()`이나 Repository에서 고르면 바이너리 하나로 배포할 수 있어요.

</details>

## 10. 참고한 글

- [The Go Programming Language Specification: Package initialization](https://go.dev/ref/spec#Package_initialization) - Go 공식 명세. 패키지 변수 → `init()` 순서, 한 번만 실행
- [Go Style Best Practices: Util packages](https://google.github.io/styleguide/go/best-practices#util-packages) - Google. `util`·`common` 이름을 피하는 이유
- [Golang 기초 (12): 패키지 & 모듈 & 워크스페이스에 대하여](https://velog.io/@vamos_eon/go-pkg-mod-work) - velog. 폴더와 패키지, 모듈 경로
- [\[Go\] init()](https://velog.io/@jwkim/effective-go-init) - velog. Effective Go의 init 정리
- [Go: init() 함수](https://velog.io/@zhyun/Go-init-%ED%95%A8%EC%88%98) - velog. 여러 패키지의 init 실행 순서
- [100 Go Mistakes #3: Misusing init functions](https://medium.com/@liuqiang9596/100-go-mistakes-and-how-to-avoid-them-3-misusing-init-functions-53d371d4500e) - Medium(영문). init에서 에러 처리가 안 되는 문제
