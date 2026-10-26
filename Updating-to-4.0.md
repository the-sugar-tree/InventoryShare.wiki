InventoryShare 3.x에서 4.0으로 업데이트할 때 알아 둘 점입니다.

## 무엇이 바뀌나요?
- 마인크래프트 **1.20.5 이상**에서는 공유·팀 인벤토리의 아이템을 마인크래프트 자체 형식으로 저장합니다(`format-version: 2`).
  - Bukkit 형식과 달리 아이템 정보가 빠지지 않습니다.
  - Spigot과 Paper 사이에서 데이터를 그대로 옮길 수 있습니다.
  - 서버 버전을 올리면 마인크래프트가 월드를 변환하는 것과 같은 방식으로 아이템도 변환됩니다.
- 1.20.4 이하에서는 지금처럼 Bukkit 형식으로 저장합니다.
- 3.x의 파일은 그대로 읽습니다. 1.20.5 이상이면 처음 시작할 때 새 형식으로 바뀌고, 바뀌기 전의 원본은 `plugins/InventoryShare/backups/`에 남습니다.

## 권장하는 업데이트 순서
**서버 버전은 그대로 둔 채 플러그인을 먼저 업데이트하세요.**

1. 지금 쓰는 마인크래프트 버전(예: 1.21.1) 그대로, 플러그인 jar만 4.0으로 바꿉니다.
2. 서버를 한 번 켰다가 끕니다. 콘솔에 아래 메시지가 나오면 변환된 것입니다.
   ```
   [ALL] 25 item(s) in inventory.yml are in Bukkit's item format (...). They will be saved in Minecraft's own item format from now on.
   The original file was backed up to plugins/InventoryShare/backups/inventory-<날짜>.yml.
   ```
3. 그다음에 서버 버전을 올립니다.

## 이미 서버 버전을 올린 뒤라면
버전을 올린 서버에서 3.x 데이터를 변환하면 콘솔에 이런 경고가 나옵니다.
```
[ALL] Some of them were saved by an older Minecraft version (data version 3955 < 4903). Reading them on a newer version may lose part of their data, ...
```
원래 데이터는 백업에 그대로 있습니다. 손실 없이 옮기려면:
1. 서버를 끄고, `backups/`의 원본을 `inventory.yml`(팀은 `teams/<팀 이름>.yml`)로 되돌립니다.
2. 예전 마인크래프트 버전의 서버에서 4.0으로 한 번 켰다가 끕니다.
3. 변환된 파일을 새 버전 서버로 옮깁니다.

## 1.20.4 이하에서 쓰고 있다면
1.20.4 이하에서는 새 형식을 쓸 수 없어서, 위의 "먼저 변환" 순서를 따를 수 없습니다. 1.20.5 이상으로 올리는 순간 변환되므로, 위 표의 "바로 변환"과 같은 손실이 생길 수 있습니다. 백업은 이때도 남습니다.

## 서버 버전을 낮추는 경우
지원하지 않습니다. 더 높은 버전에서 저장된 아이템은 읽지 않고 건너뛰며, 원본은 `backups/`에 `-dv<데이터 버전>`이 붙은 이름으로 남습니다.

## Linux에서 3.x를 쓰던 경우: 팀 인벤토리
3.x는 Linux에서 팀 인벤토리를 `plugins/InventoryShare/\teams/`라는 이름의 폴더에 저장했습니다. 4.0은 `plugins/InventoryShare/teams/`에서 읽습니다. 서버를 끈 상태에서 파일을 옮겨 주세요.
```sh
cd plugins/InventoryShare
mkdir -p teams && mv '\teams'/*.yml teams/
```
