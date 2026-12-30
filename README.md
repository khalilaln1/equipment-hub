<img src="hero.svg" alt="Equipment Hub, a ServiceNow scoped application. Someone writes: I need a laptop, urgent. The assistant finds one and waits for Confirm. The laptop goes from Available to Loaned to Available again." width="100%">

**[Get the app](https://onlyflows.tech/content/ai-equipment-assistant-gemini-in-a-scoped-app)** | **[Meet the developer](https://github.com/khalilaln1)** | **[Ask me for a live demo](mailto:khalilalouanekp@gmail.com)**

Every company owns laptops, phones and screens. Then come the questions: who has it, is it free, when is it coming back? Equipment Hub answers them inside ServiceNow, and keeps the answers true by itself.

## The life of one laptop

| | What happens | What does the work |
|---|---|---|
| **1** | Someone asks, with a form or in one sentence | Record Producer, [AI assistant](5b58c3130fb7cf9054dc4bc530d1b26e/update/sys_script_include_571446360fb4db1054dc4bc530d1b2cf.xml) |
| **2** | The request goes to the right branch: critical, or not available | [Triage flow](5b58c3130fb7cf9054dc4bc530d1b26e/update/sys_hub_flow_c0da72fb0fc8931054dc4bc530d1b2e1.xml) |
| **3** | Work starts, but only if the laptop is really free | [Availability rule](5b58c3130fb7cf9054dc4bc530d1b26e/update/sys_script_6690f12f0f80131054dc4bc530d1b248.xml) |
| **4** | The laptop becomes *Loaned*. Nobody updates it by hand | [Loan rule](5b58c3130fb7cf9054dc4bc530d1b26e/update/sys_script_4678edeb0f40131054dc4bc530d1b24c.xml) |
| **5** | It comes back, and it is free for the next person | [Return rule](5b58c3130fb7cf9054dc4bc530d1b26e/update/sys_script_a9ac29ab0f00131054dc4bc530d1b2c7.xml) |
| **6** | The closing sends an event, and the event prepares the email | [Event rule](5b58c3130fb7cf9054dc4bc530d1b26e/update/sys_script_763b9bfb0fcc931054dc4bc530d1b2c2.xml) |

## Four ways in, one set of rules

<img src="doors.svg" alt="Four ways in: catalog form, AI assistant, REST API and CSV import. All of them pass the server rules before anything is saved in Equipment Request or Equipment." width="100%">

A form can be polite about bad data. An API and an import will not be. So the rules live on the server, where every entry has to pass.

## Decisions I can defend

**The AI translates. ServiceNow decides.**
Gemini receives one sentence and returns structured data. It never sees the inventory. The app accepts only 6 search fields, 4 categories and 1 to 5 items, and nothing is created until the person clicks Confirm.

**Hidden is not the same as protected.**
The manager's comment is protected by an ACL, not only hidden on the form. It stays private in lists and in API calls too. In total: 3 roles and 17 ACLs, down to a single row or field.

**A success message is a promise.**
My first API answered `201 Created` when nothing had been created. A Data Policy had refused the record in silence. Now [the script](5b58c3130fb7cf9054dc4bc530d1b26e/update/sys_ws_operation_77eaa1f60ff0db1054dc4bc530d1b27e.xml) checks before it speaks:

```javascript
var id = gr.insert();
if (!id) {
  return new sn_ws_err.BadRequestError('Record not created: ' + gr.getLastErrorMessage());
}
response.setStatus(201);
```

**Build on what exists.**
Requests extend the Task table, so states, priority, assignment and history come from the platform. My code only does what the platform doesn't.

## Tested, with results

| I tried to | The app answered |
|---|---|
| Create equipment from Postman, with a dedicated integration user | `201`, created by that user, not by admin |
| Send it without a name | `400`, "name is required" |
| Skip the asset tag through the Table API | `403`, refused by the Data Policy |
| Import equipment that already exists | 2 updated, 0 duplicates |
| Import a list with retired equipment | 3 inserted, 2 retired items ignored |

## What's inside

| | |
|---|---|
| **Data** | 4 tables: Equipment, Equipment Request and 2 for imports |
| **Server** | 6 Business Rules, 4 Script Includes, 2 Data Policies, 2 flows |
| **Screen** | 3 Client Scripts with GlideAjax, 2 UI Actions, 1 UI Page with voice input in English and French |
| **Integration** | 1 Scripted REST API, outbound calls with RESTMessageV2, 2 Transform Maps |
| **Security** | 3 roles, 17 ACLs, User Criteria on the catalog form |

## Install it

**The short way:** download it for free from [OnlyFlows](https://onlyflows.tech/content/ai-equipment-assistant-gemini-in-a-scoped-app).

**From this repository:**

1. Fork it, so your instance can save to its own copy.
2. In ServiceNow Studio, choose **Import From Source Control** and give the address of your fork, with the branch `sn_instances/dev446479`.
3. Give your users one of the three roles: `user`, `manager` or `admin`.
4. For the AI assistant, put your own Gemini key in the property `x_2057823_equipm_0.ai_api_key`. Everything else works without it.

## Who built this

I'm **Khalil Alouane**, ServiceNow Developer in Marrakech, certified CSA and CAD. I designed, built and tested this application myself, from an empty page to version 1.0.1.

If you like how this one was made, imagine it with your team's problem instead of a laptop. **[Write to me](mailto:khalilalouanekp@gmail.com)** or **[find me on LinkedIn](https://www.linkedin.com/in/khalilalouane)**: twenty minutes, and I'll show it to you live.

<details>
<summary><b>En français</b></summary>
<br>

Equipment Hub gère le matériel d'une entreprise dans ServiceNow, de la demande au retour. L'application vérifie la disponibilité, change le statut toute seule, protège les données avec 17 ACL, et s'ouvre aux autres systèmes avec une API REST. Un assistant IA comprend une simple phrase, et rien n'est créé sans confirmation.

Je suis Khalil Alouane, développeur ServiceNow certifié CSA et CAD, disponible immédiatement. **[Écrivez-moi](mailto:khalilalouanekp@gmail.com)**, je vous la montre en vingt minutes.

</details>
