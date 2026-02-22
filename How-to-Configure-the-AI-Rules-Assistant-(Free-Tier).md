# How to Configure the AI Rules Assistant (Free Tier)

This module allows the **Game Master** to ask rule questions directly within the Quick Rules window. By typing a question into the search bar and clicking the AI button, you can get answers based on the Daggerheart text.

### ⚠️ IMPORTANT DISCLAIMERS
*   **Your Responsibility:** You are solely responsible for your Google account and any settings you configure. While Google currently offers a generous free tier for personal use, it is your responsibility to ensure you do not enable paid billing unless you intend to. The creators of this module are not responsible for any charges incurred on your Google account.
*   **GM Exclusive:** Due to the limitations of the free API quota, this feature is restricted to the **Game Master only**. It cannot be shared with players.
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

### Step 3: How to Use
1.  Open the **Quick Rules** window (Shift + D).
2.  If you configured the API key correctly, you will see a new **AI Button** next to the search bar.
3.  Type your question into the **Search Bar** (e.g., "What happens when I die?").
4.  Click the **AI Button**.
5.  The AI will process your request and display the answer.