# Japan_Taxi

유튜브 채널에서 공개한 일본어 회화 시리즈의 **음성 파일 + 팟캐스트 RSS 피드** 저장소입니다.
`JapanRadio` 앱은 이 저장소의 `feed.xml` 을 주소 하나로 받아 회차 목록을 만듭니다.

## 폴더 구조

| 폴더 | 시리즈 | 피드 | 파일 |
|---|---|---|---|
| `taxi/` | 택시에서 배우는 일본어 (전 8편) | `taxi/feed.xml` | `taxi/taxi-01.mp3` ~ `taxi/taxi-08.mp3` |
| `n5/` | JLPT N5 (24편 예정) | `n5/feed.xml` | `n5/n5-01.mp3` ~ |

- 피드 주소 (raw): `https://raw.githubusercontent.com/busanmarine/Japan_Taxi/main/taxi/feed.xml`
- `JapanRadio` 앱의 **택시에서 배우는 일본어** 강좌가 이 피드를 읽습니다.

## 규칙

1. **파일 이름은 영문·숫자만** 씁니다 (URL 안전): `taxi/taxi-01.mp3`, `n5/n5-01.mp3`.
   한글·공백·특수문자는 URL 인코딩 문제와 앱 재생 오류를 만들 수 있습니다.
2. **피드에는 Part 01 → Part 08 처럼 오름차순으로** `<item>` 을 적습니다.
   `JapanRadio` 의 RSS 파서는 피드에 적힌 순서를 그대로 재생 순서로 씁니다.
   (새 회차는 목록 맨 끝에 붙이고, `<guid>` 는 한번 정한 값을 바꾸지 않습니다 — 이어듣기 기록이 guid 로 이어집니다.)
3. `<enclosure url="…" length="파일의 정확한 바이트 크기" type="audio/mpeg" />` —
   `length` 는 `wc -c <파일>` 또는 `stat -c %s <파일>` 값과 같아야 합니다.
4. `<itunes:duration>` 은 초(정수)로 적습니다. 예: 12분 11초 → `731`.
5. 파일당 100MB 미만, MP3(48kHz 스테레오 104kbps 내외)로 올립니다.

## JLPT N5 시리즈 추가 방법 (`n5/`)

1. `n5/` 폴더를 만들고 MP3 를 `n5/n5-01.mp3`, `n5/n5-02.mp3` … 로 올립니다.
2. `taxi/feed.xml` 을 복사해 제목·설명·enclosure·guid(`japan-n5-n5-01` 형식)·duration 만 바꿔 `n5/feed.xml` 을 만듭니다.
   - 채널 제목 예: `JLPT N5 일본어`
   - `guid`: `japan-n5-n5-01` ~ `japan-n5-n5-24`
   - `<item>` 순서: n5-01 → n5-24 오름차순
3. 커밋·푸시하면 `https://raw.githubusercontent.com/busanmarine/Japan_Taxi/main/n5/feed.xml` 이 바로 공개됩니다.
   (앱에 `n5` 코스를 추가하면 새 회차가 자동으로 뜹니다.)
4. 올린 뒤 확인:
   ```bash
   curl -sI https://raw.githubusercontent.com/busanmarine/Japan_Taxi/main/n5/feed.xml | head -1
   curl -sI -H "Range: bytes=0-1023" https://raw.githubusercontent.com/busanmarine/Japan_Taxi/main/n5/n5-01.mp3 | head -1
   ```
