# GLPi API Error Reference

| Error Code | Meaning | What to do |
|---|---|---|
| `ERROR_ITEM_NOT_FOUND` | The itemtype/id doesn't exist | Check the ID is valid |
| `ERROR_BAD_ARRAY` | HTTP body must be an array of objects | Fix the JSON payload structure |
| `ERROR_METHOD_NOT_ALLOWED` | Invalid or disallowed resource | Check the endpoint URL and HTTP method |
| `ERROR_RIGHT_MISSING` | User profile lacks permissions | Switch profile or ask admin for rights |
| `ERROR_SESSION_TOKEN_INVALID` | Session expired or invalid | Re-run initSession |
| `ERROR_SESSION_TOKEN_MISSING` | No Session-Token header | Add the header to your request |
| `ERROR_APP_TOKEN_PARAMETERS_MISSING` | API requires App-Token | Add App-Token header |
| `ERROR_WRONG_APP_TOKEN_PARAMETER` | App-Token doesn't exist in config | Check the token value |
| `ERROR_NOT_DELETED` | Item must be trashed before purging | Delete without `force_purge` first, then purge |
| `ERROR_NOT_ALLOWED_IP` | Client IP not in API allowlist | Check API config in GLPi admin |
| `ERROR_LOGIN_PARAMETERS_MISSING` | Need login+password or user_token | Provide credentials |
| `ERROR_LOGIN_WITH_CREDENTIALS_DISABLED` | Password login disabled | Use user_token instead |
| `ERROR_GLPI_LOGIN_USER_TOKEN` | Invalid user_token | Check user preferences in GLPi |
| `ERROR_GLPI_LOGIN` | Login failed (core issue) | Check user account and GLPi logs |
| `ERROR_ITEMTYPE_NOT_FOUND_NOR_COMMONDBTM` | Unknown endpoint | The itemtype doesn't exist — check spelling |
| `ERROR_SQL` | SQL error in GLPi core | Check GLPi logs (files/_logs/) |
| `ERROR_RANGE_EXCEED_TOTAL` | Range exceeds available data | Lower the range values |
| `ERROR_GLPI_ADD` | Failed to add item | Check required fields and GLPi logs |
| `ERROR_GLPI_PARTIAL_ADD` | Some items failed in bulk add | Check individual results in response |
| `ERROR_GLPI_UPDATE` | Failed to update item | Check field names and permissions |
| `ERROR_GLPI_PARTIAL_UPDATE` | Some items failed in bulk update | Check individual results |
| `ERROR_GLPI_DELETE` | Failed to delete item | Check permissions and item state |
| `ERROR_GLPI_PARTIAL_DELETE` | Some items failed in bulk delete | Check individual results |
| `ERROR_MASSIVEACTION_KEY` | Invalid massive action key | Run getMassiveActions to see valid keys |
| `ERROR_MASSIVEACTION_NO_IDS` | No IDs provided for massive action | Include `ids` array in payload |
| `ERROR_FIELD_NOT_FOUND` | searchText field doesn't exist | Use a valid column name from the table |
| `ERROR_UNKNOWN` | Unclassified error | Check server logs |
