## 1. Fork this repository to your own GitHub account.
You will be using the Cloudlfare GitHub integration so need to have this repo in your own account.

## 2. In Cloudflare, create a Workers KV namespace:
* Go to `Storage  & Databases` -> `Workers KV` -> `Create Instance`.
<img width="1362" height="auto" alt="1  Go to Workers   Pages -  KV -  Create Instance" src="https://github.com/user-attachments/assets/209861eb-e5fe-4bb7-bda0-c5f0a95554ab" />

* Name: `managed-component-mixpanel-kv`.
<img width="710" height="350" alt="2  Name managed-component-mixpanel-kv" src="https://github.com/user-attachments/assets/f4e50113-1e8f-4f43-956a-66e51bc38ca7" />

* Copy the generated Namespace ID (32-char hex) and save it.
<img width="1380" height="auto" alt="3  Copy the generated Namespace ID" src="https://github.com/user-attachments/assets/a223e8c9-25db-4b6d-a753-1abb7d96b40a" />

## 3. Create the Worker:
* Go to `Workers & Pages` -> `Create Application`.
<img width="1367" height="auto" alt="4  Create the Worker" src="https://github.com/user-attachments/assets/694a1812-6fd4-4620-ac1e-bd60da6b4470" />

* Click `Continue with GitHub`
<img width="614" height="425" alt="5  Create the Worker - GitHub" src="https://github.com/user-attachments/assets/1250c352-7cc2-4143-ab58-5f15cd29bc24" />

* Connect your GitHub account, then select the forked repo in your account
<img width="625" height="376" alt="6  Create the Worker - Select the Repo" src="https://github.com/user-attachments/assets/216ff370-cf4d-4a2e-ab8a-ab6dad36c023" />

* Set up your application
   - Build command: `npm run build`
   - Deploy command:

`KV_ID="${KV_NAMESPACE_ID:-$KV_NAMESPACE_ID_FALLBACK}"; test -n "$KV_ID" || { echo "Missing KV namespace ID"; exit 1; }; sed "s/__KV_NAMESPACE_ID__/$KV_ID/g" wrangler.custom-mc.template.toml > wrangler.custom-mc.toml && printf "y\nn\n" | NPM_CONFIG_CACHE=/tmp/.npm npx --yes managed-component-to-cloudflare-worker ./dist/index.js custom-mc-managed-component-mixpanel ./wrangler.custom-mc.toml`

<img width="617" height="auto" alt="7  Create the Worker - Set up your application" src="https://github.com/user-attachments/assets/62113d87-f8b1-46bc-a7e6-ea013d4c2b82" />

   - In Advanced settings add the variable
     - Variable name: `KV_NAMESPACE_ID`
     - KV Namespace: the Namespace ID (32-char hex) you copied above

<img width="596" height="auto" alt="Screenshot 2026-02-18 at 12 04 07" src="https://github.com/user-attachments/assets/2aea37c3-ce96-4c29-9b70-57808a3f3c54" />

* Deploy
