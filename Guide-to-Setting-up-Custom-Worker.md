# Cloudflare Worker Setup
1. Fork this repository to your own GitHub account.

2. In Cloudflare, create a Workers KV namespace:
* Go to `Storage  & Databases` -> `Workers KV` -> `Create Instance`.
<img width="1362" height="auto" alt="1  Go to Workers   Pages -  KV -  Create Instance" src="https://github.com/user-attachments/assets/209861eb-e5fe-4bb7-bda0-c5f0a95554ab" />

* Name: `managed-component-mixpanel-kv`.
<img width="710" height="350" alt="2  Name managed-component-mixpanel-kv" src="https://github.com/user-attachments/assets/f4e50113-1e8f-4f43-956a-66e51bc38ca7" />

3. Create the Worker:
* Go to `Workers & Pages` -> `Create Application`.
<img width="1367" height="auto" alt="4  Create the Worker" src="https://github.com/user-attachments/assets/694a1812-6fd4-4620-ac1e-bd60da6b4470" />

* Click `Continue with GitHub`
<img width="614" height="425" alt="5  Create the Worker - GitHub" src="https://github.com/user-attachments/assets/1250c352-7cc2-4143-ab58-5f15cd29bc24" />

* Connect your GitHub account, then select the forked repo in your account
<img width="625" height="376" alt="6  Create the Worker - Select the Repo" src="https://github.com/user-attachments/assets/216ff370-cf4d-4a2e-ab8a-ab6dad36c023" />

* Set up your application
* Build command: `npm run build`
* Deploy command:
`KV_ID="${KV_NAMESPACE_ID:-$KV_NAMESPACE_ID_FALLBACK}"; test -n "$KV_ID" || { echo "Missing KV namespace ID"; exit 1; }; sed "s/__KV_NAMESPACE_ID__/$KV_ID/g" wrangler.custom-mc.template.toml > wrangler.custom-mc.toml && printf "y\nn\n" | npx managed-component-to-cloudflare-worker ./dist/index.js custom-mc-managed-component-mixpanel ./wrangler.custom-mc.toml`
<img width="617" height="614" alt="7  Create the Worker - Set up your application" src="https://github.com/user-attachments/assets/62113d87-f8b1-46bc-a7e6-ea013d4c2b82" />

* Deploy (it will not install the first time)

4. Add Binding 
* Go to `Workers & Pages` -> `custom-mc-managed-component-mixpanel` -> `Bindings` -> `Add Binding`
<img width="1390" height="auto" alt="8  Add binding" src="https://github.com/user-attachments/assets/a54aae84-d256-4e5a-b95d-43840b2e6d12" />

* Select KV namespace and click `Add Binding`
<img width="800" height="808" alt="9  Binding - select kv" src="https://github.com/user-attachments/assets/c12d75a9-fa4e-4cf0-a8ec-e410561df907" />

* Update the fields:
* Variable name: `KV`
* KV namespace: `managed-component-mixpanel-kv`
<img width="700" height="419" alt="10  KV namespace" src="https://github.com/user-attachments/assets/e36610e2-c3a1-4ca2-a6e9-00994ab92cce" />

* Binding will now be connected.
<img width="1032" height="auto" alt="11  Connected Binding" src="https://github.com/user-attachments/assets/19a22987-9368-4278-9b11-5209ac18f175" />

5. Setup Variable for KV Namespace
* Go to `Storage  & Databases` -> `Workers KV` > `managed-component-mixpanel-kv`
* Copy the generated Namespace ID (32-char hex).
<img width="1380" height="auto" alt="3  Copy the generated Namespace ID" src="https://github.com/user-attachments/assets/a223e8c9-25db-4b6d-a753-1abb7d96b40a" />

* Go to `Workers & Pages` -> `custom-mc-managed-component-mixpanel` -> `Settings` -> `Build` -> `Variables and secrets`
<img width="934" height="578" alt="12  Add variable" src="https://github.com/user-attachments/assets/e2fc36b1-474b-47cd-928a-0b78efc22c61" />

* Click to add variable.
* Variable name: `KV_NAMESPACE_ID`
* KV Namespace: the Namespace ID (32-char hex) you copied above
<img width="397" height="auto" alt="13  Build environment variable" src="https://github.com/user-attachments/assets/192548d3-e071-40ea-8712-214d6fd709b7" />

* Click Save.

6. Redeploy
* Go to `Workers & Pages` -> `custom-mc-managed-component-mixpanel` -> `Deployments` -> `View Build`
<img width="1368" height="auto" alt="14  Redeploy" src="https://github.com/user-attachments/assets/d3be5525-23a8-4b29-ab04-5e41f6c1fceb" />

* Click `Retry build`
<img width="1375" height="auto" alt="15  Redeploy" src="https://github.com/user-attachments/assets/9b28b9bb-877b-463b-8107-541a9563272f" />

* Build should now deploy successfully
