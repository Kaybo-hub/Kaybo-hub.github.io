---
title: "Hotel of Horrors"
excerpt: "LLM-driven enemy AI in a Unity horror game capstone."
header:
  teaser: /assets/images/hotel_of_horrors.png
---

A first-person horror game built in Unity as my capstone project. Rather than
scripted dialogue trees, enemies hold real conversations with the player
through a locally-hosted LLM (via Ollama) - and the *outcome* of that
conversation directly changes what happens on the next level.

#### Personality-Driven Enemies

Each enemy is assigned one of three distinct personalities at runtime -
**Tyrant**, **Chaotic**, or **Melancholic** - each defined by a detailed
system prompt controlling tone, behaviour, and even speech style. The
Melancholic bellhop, for example, is restricted to vocabulary and references
appropriate to the mid-1900s, reinforcing its character through *how* it
speaks, not just what it says.

{% raw %}
```csharp
private Dictionary<string, string> personalities = new Dictionary<string, string>
{
    {"Tyrant", "You are a male monster bellhop of fury..."},
    // Chaotic, Melancholic personalities follow the same structure
};
```
{% endraw %}

#### Turning Conversation Into Gameplay

The model doesn't just chat - it scores the player's responses on a 0–100
scale embedded directly in its own output (e.g. `"Your response here." [62]`),
which gets parsed out before the player ever sees it:

{% raw %}
```csharp
Match match = Regex.Match(response.ToString(), pattern);
if (match.Success)
{
    emotion = int.Parse(match.Groups[1].Value);
    if (emotion <= 0 || emotion >= 100 || chatCount >= 2)
        await EndOfConversation();
}
```
{% endraw %}

Conversations are also capped - at an extreme score or after 3 exchanges,
whichever comes first - so dialogue can't drag on or be farmed indefinitely
for a guaranteed positive outcome.

That score then drives real gameplay effects on the following level -
different personalities trigger different consequences:

| Personality | Low Score Effect | High Score Effect |
|---|---|---|
| Tyrant | Screen blur (render scale drops) | Player speed boost |
| Melancholic | Timed power outage | X-ray vision enabled |
| Chaotic | Delivery destination randomized | Deliveries accepted to any room |

#### Syncing Dialogue, Voice, and Gameplay

Each model response feeds three systems from a single API call: the gameplay
scoring shown above, the on-screen dialogue text, and real-time voice synthesis
through ElevenLabs. To keep these in sync - so gameplay doesn't continue while
an enemy is still mid-sentence - the game bridges Unity's coroutine system
with `async`/`await` using a `TaskCompletionSource`:

{% raw %}
```csharp
private async Task WaitForAudioToFinish()
{
    var tcs = new TaskCompletionSource<bool>();
    StartCoroutine(WaitForAudioCoroutine(tcs));
    await tcs.Task;
}

private IEnumerator WaitForAudioCoroutine(TaskCompletionSource<bool> tcs)
{
    yield return new WaitUntil(() => audioSource.isPlaying);
    yield return new WaitWhile(() => audioSource.isPlaying);
    tcs.SetResult(true);
}
```
{% endraw %}

This lets the `async` conversation logic simply `await` the coroutine as if it
were a normal task, rather than juggling callbacks or polling state manually.