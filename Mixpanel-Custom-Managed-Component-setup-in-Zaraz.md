1. Go to `Delivery & performance` -> `Web tag management` -> `Tag setup`.
2. Click `Add new tool`.
3. Select `Workers`, then choose `custom-mc-managed-component-mixpanel`.
4. Continue and grant required permissions.
5. Name and configure the tool:
   - Settings:
     - `isEU` = `true` for EU data residency projects.
     - Leave `isEU` `false` for US projects.
   - Default fields:
     - `@token` = Mixpanel project token.
6. Continue, enable tracking actions as needed, then save and publish.