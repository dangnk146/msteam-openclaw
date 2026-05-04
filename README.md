# OpenClaw MS Teams Patches

Các patch fix cho OpenClaw MS Teams integration.

## Patches đã áp dụng

### 1. `src-BObDb6jN.js` — File attachment + aadGroupId fix
- **File attachment:** Trigger Graph API download cho `contentType: "reference"` (SharePoint files)
- **aadGroupId:** Dùng `team.aadGroupId` thay vì `team.id` khi build Graph API URL

### 2. `probe-CjLA1BfT.js` — Thread reply + Email mention
- **Thread reply:** Proactive send (cron job) reply đúng thread thay vì tạo thread mới
- **Email mention:** `isValidTeamsId()` chấp nhận email format (UPN) cho @mention

## Cài đặt trên máy mới

```bash
# 1. Clone repo
git clone git@github.com:dangnk146/msteam-openclaw.git

# 2. Tìm đường dẫn dist của openclaw
DIST=$(find ~/.nvm/versions/node -name "src-BObDb6jN.js" -path "*/openclaw/dist/*" 2>/dev/null | head -1 | xargs dirname)
echo "Dist path: $DIST"

# 3. Copy patches
cp patches/src-BObDb6jN.js "$DIST/"
cp patches/probe-CjLA1BfT.js "$DIST/"
cp patches/graph-users-BEuPEsk1.js "$DIST/"

# 4. Restart gateway
sudo systemctl restart openclaw-gateway.service
```

## Azure Permissions cần thiết

App Registration của bot cần permission:

| Permission | Type |
|---|---|
| `ChannelMessage.Read.All` | Application |

## Lưu ý

- Patch bị mất khi update OpenClaw → chạy lại bước cài đặt sau mỗi lần update
- Không commit `openclaw.json` (chứa credentials)
