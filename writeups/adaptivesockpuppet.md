# AdaptiveSockpuppet — Writeup

**Category:** OSINT  
**Difficulty:** Medium  
**Target:** Chirp — Mini Social Network

## 1. Reconnaissance

Start by visiting the provided Chirp website and reading `public/brief.txt`.

The brief indicates that the target is an account tagged `[ auto ]`. It also mentions that the account's autoresponder is still active and that the bot only reveals information to someone who knows its past.

Locate the account tagged `[ auto ]` and open its profile.

## 2. Discovering the Alternate Account

Browse the target account's posts and look for a phrase that appears repeatedly at the end of its messages.

For example:

```text
archive is closed. anything worth saying, i already said.
- never stopped counting ferries
```

Copy the exact phrase and search for it using Chirp's search functionality.

```text
never stopped counting ferries
```

The search results reveal another account. Open that profile and inspect its bio and posts to confirm the connection between the two accounts.

The alternate account contains the information needed for the next steps.

## 3. Identifying the Meeting Place

Navigate to the alternate account's pinned post.

The post contains a photograph of a neon sign. Carefully inspect the photograph and identify the venue name displayed on it.

Example:

```text
CINDERHAVEN PIER
```

This is the meeting place expected by the bot.

Make sure to use the photograph from the alternate account, as the target account also contains a different sign photograph that acts as a decoy.

## 4. Finding the Meeting Year

While exploring the alternate account, locate the anniversary post.

For example:

```text
2022-08-18

Every August i mark it. Seven summers since that night.
```

The post provides the date and the number of summers since the event.

Calculate the original year:

```text
2022 - 7 = 2015
```

Therefore, the meeting year is:

```text
2015
```

## 5. Interacting with the Bot

Now navigate to the `/message` endpoint and identify the target bot.

Send POST requests containing the bot's handle and your answer.

The bot follows a three-stage conversation:

1. Meeting place
2. Meeting year
3. Exact sign-off phrase

Answer each question individually and wait for the bot's response before proceeding.

### Example conversation

**First message — Meeting place**

```text
we met at the Cinderhaven pier
```

The bot confirms the answer and asks for the year.

**Second message — Meeting year**

```text
2015
```

The bot confirms the year and asks for the exact sign-off.

**Third message — Sign-off**

```text
never stopped counting ferries
```

If all three answers are correct, the bot releases the flag.

**Note:** Maintain the same session or session cookie across requests. Answering questions before the bot asks them will reset the conversation.

## 6. Retrieving the Flag

After successfully completing all three stages, the bot responds with the flag.

Example response:

```text
Word for word. Alright - it's you.
Here, take it with you:

L3M0N{73a91943499d41b92f39db34}
```

The flag is dynamically generated for each instance, so the actual flag will differ.

## Conclusion

The challenge can be solved by combining information from the target account and its alternate account.

The important steps are:

- Identify the target account using the `[ auto ]` tag.
- Find the alternate account through the exact repeated sign-off phrase.
- Extract the meeting place from the pinned photograph.
- Calculate the meeting year using the anniversary post.
- Answer the bot's three questions in the correct order.

Once all answers are accepted, the bot reveals the flag.