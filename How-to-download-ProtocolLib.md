1. 버전에 맞는 ProtocolLib을 다운로드 합니다.

| 서버 버전      | ProtocolLib | 필요 Java | 다운로드                                                                                   |
|----------------|-------------|-----------|--------------------------------------------------------------------------------------------|
| 1.12 – 1.12.2  | 4.4.0       | 8 이상    | [GitHub 릴리스 4.4.0](https://github.com/dmulloy2/ProtocolLib/releases/tag/4.4.0)          |
| 1.13 – 1.21.1  | 5.3.0       | 8 이상    | [GitHub 릴리스 5.3.0](https://github.com/dmulloy2/ProtocolLib/releases/tag/5.3.0)          |
| 1.21.2 – 1.21.8 | 5.4.0      | 17 이상   | [GitHub 릴리스 5.4.0](https://github.com/dmulloy2/ProtocolLib/releases/tag/5.4.0)          |
| 1.21.9 – 26.x  | 개발 빌드   | 21 이상   | [Jenkins 최신 안정 빌드](https://ci.dmulloy2.net/job/ProtocolLib/lastStableBuild/)          |

개발 빌드는 아래 표를 참고해서 다운로드 해주세요.

| 서버   | 받을 파일                |
|--------|--------------------------|
| Paper  | `ProtocolLib.jar`        |
| Spigot | `ProtocolLib-Spigot.jar` |

> [!warning]
> Spigot 서버에 `ProtocolLib.jar`를 넣으면 ProtocolLib이 불러와지지 않습니다. 꼭 `ProtocolLib-Spigot.jar`를 받으세요.

2. `plugins/` 폴더에 넣으면 됩니다.

서버를 켰을 때 콘솔에 `[InventoryShare] ProtocolLib 플러그인이 감지되었습니다.`가 나오면 정상입니다.