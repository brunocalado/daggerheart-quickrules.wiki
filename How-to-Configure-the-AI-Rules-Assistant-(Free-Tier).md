# How to Configure the AI Rules Assistant (Free Tier)

This module allows you to ask rule questions directly in the chat using the `/h` command (e.g., `/h how does armor work?`). To enable this, you need a free API Key from Google.

### ⚠️ IMPORTANT DISCLAIMERS
*   **Your Responsibility:** You are solely responsible for your Google account and any settings you configure. While Google currently offers a generous free tier for personal use, it is your responsibility to ensure you do not enable paid billing unless you intend to. The creators of this module are not responsible for any charges incurred on your Google account.
*   **Quota Limits:** To answer your questions accurately, the module sends the **entire** Daggerheart text to the AI every time you ask a question. This is a "large request."
    *   **What this means:** The free tier has limits on how much text can be processed per minute and per day. Because the requests are large, you might only be able to ask a few questions in a short period before you have to wait a minute or two.
    *   **Best Use:** This feature is designed for occasional rule checks during a game, not for long, continuous conversations.

---

### Step 1: Get Your Free API Key
1.  Go to **Google AI Studio**.
2.  Sign in with your Google (Gmail) account.
3.  Click the blue button that says **"Create API key"**.
4.  If asked, select "Create API key in a new project".
5.  A window will pop up showing a long string of random letters and numbers. This is your **API Key**.
6.  Click the **Copy** button to copy it to your clipboard. (Do not share this key with others).

### Step 2: Configure Foundry VTT
1.  Open your Foundry VTT world.
2.  Go to the **Game Settings** tab (the gears icon on the right).
3.  Click on **Configure Settings**.
4.  Click on the **Module Settings** tab.
5.  Find **Daggerheart Quick Rules** in the list.
6.  Paste your copied key into the **Gemini API Key** field.
7.  In the **Gemini Model** dropdown, select **"Gemini 2.5 Flash Lite"** (or "Flash").
    *   *Tip: The "Lite" or "Flash" models are faster and usually have higher limits for the free tier.*
8.  Click **Save Changes**.

### Step 3: Test It
1.  Go to the chat tab in Foundry.
2.  Type: `/h what happens when I die?`
3.  The AI should think for a moment and then reply with the rules based on the Daggerheart text.
