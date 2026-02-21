# rank-cat-share-urge

Ranks cat pictures by the strength of the urge to share each one — the compulsion a viewer feels to immediately show the image to someone else.

## What It Measures

This function does not measure how beautiful, well-composed, or technically impressive a cat picture is. It measures something far more specific: the social urgency the image creates. The highest-ranking images are the ones that make sharing feel like a reflex rather than a choice — the ones that are too good to keep to oneself.

The function evaluates three qualities that together compose this impulse:

### Emotional Immediacy

How quickly and forcefully the image provokes a gut reaction. The most shareable cat pictures hit instantly — a laugh, a gasp, an involuntary smile — without requiring context, explanation, or a second look. This is the ignition of the share impulse. If the image does not produce a fast, visceral emotional event in the first half-second, the reflex to share never fires. Images that are charming only upon reflection or that reward slow appreciation score lower on this dimension, regardless of their other virtues.

### Universal Resonance

How broadly the image's emotional impact transfers across different viewers. This is the difference between "I love this" and "everyone will love this." The urge to share is an act of prediction — the sharer is betting the recipient will feel what they felt. When that bet feels like a sure thing, the urge intensifies. Images that tap into universally recognized experiences of cats — the absurdity of their physics-defying poses, the contrast between feline dignity and ridiculousness, the tenderness of certain sleeping postures — score highest. Images whose appeal depends on niche humor, personal association, or specific context score lower, even if they are individually powerful.

### The Surplus That Demands a Witness

The degree to which experiencing the image alone feels incomplete. Some cat pictures are satisfying to view privately — lovely, funny, sweet, and whole. But certain images create an emotional surplus that has no release valve except another person's reaction. They produce a low-grade compulsion where keeping the image to oneself feels like hoarding something that was meant to circulate. This quality is what separates pleasant images from contagious ones — the difference between "this is great" and "someone else has to see this right now."

## Input

The function accepts an array of cat images (minimum 2). Images may be of any quality, style, or subject — professional photographs, phone snapshots, screenshots, kittens, elderly cats, one cat or several. No metadata or context is required; each image is evaluated purely on the emotional event it produces when viewed.

```json
{
  "type": "array",
  "minItems": 2,
  "items": {
    "type": "image"
  }
}
```

## Output

A probability vector — an array of numbers, one per input image, that sum to approximately 1. Higher values indicate a stronger predicted urge to share. The output preserves the same ordering as the input: the first score corresponds to the first image, the second score to the second image, and so on.

For example, given 4 cat pictures, an output of `[0.05, 0.60, 0.10, 0.25]` indicates the second image produces by far the strongest sharing compulsion, while the first image is something a viewer would likely enjoy privately and scroll past without reaching for the send button.

## How It Works

The function uses three vector completion tasks, each targeting one of the three qualities described above. Each task frames the cat images as potential assistant responses to a conversational prompt designed to elicit the specific quality:

1. **Immediacy task** — A user requests a cat picture that hits like a lightning bolt. The model's preference among the candidate images reveals which ones produce the strongest instant emotional impact.

2. **Resonance task** — A system prompt establishes a maximally diverse audience (boss, grandmother, teenager, distant acquaintance), and the user asks for the image guaranteed to work on all of them. The model's preference reveals which images have the broadest emotional reach.

3. **Witness task** — A multi-turn conversation precisely defines the feeling of needing to share before requesting the image that creates it. The model's preference reveals which images generate the strongest compulsion to pass along.

The function's final output is the weighted combination of scores across all three tasks, capturing the full triangle of qualities that compose the urge to share.

## Use-Cases

- **Social media curation** — Predict which cat images in a feed will generate organic sharing and forwarding behavior.
- **Content selection** — Help creators choose, from a batch of cat photos, the single image most likely to travel across group chats and social platforms.
- **Messaging suggestions** — Surface the most share-worthy cat pictures when a user is browsing for something to send.
- **Feed ranking** — Prioritize cat content that drives engagement through sharing rather than passive consumption.
- **Virality estimation** — Identify which cat images possess the emotional charge that makes content contagious.

## What It Does Not Measure

- **Aesthetic quality** — A technically stunning photo may rank low if it inspires admiration without the impulse to share.
- **Personal sentiment** — An image that deeply moves one specific viewer but wouldn't land for others ranks lower than one with broad transferable impact.
- **Technical merit** — Composition, lighting, resolution, and photographic skill are irrelevant. A blurry phone photo of a cat in an impossibly small box may outrank a professional portrait.
- **General likability** — Many images are pleasant without being shareable. This function specifically targets the threshold where enjoyment becomes compulsion.