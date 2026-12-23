# Muse Video 2 prompts

Fill every [slot] and delete the brackets, so `@Image[n]` becomes `@Image1`. One exact detail beats a list of adjectives.

## The character sheet

For an image model, 16:9. Send it with `enhancePrompt` false.

```text
A reference sheet of one person, photographed on a plain mid-grey studio backdrop. Four views in a row, the same person each time: a head and shoulders portrait facing the camera, then full length from the front, from the side and from the back, all at one scale with hair and feet in frame. Standing easily, arms down, face at rest.

The person: [age], [where from], [build], an ordinary face. [Skin tone and where it reddens]. [Two or three small marks and where they are]. [Eyes]. [Eyebrows, and how they differ]. [Nose, jaw and lips in plain shapes]. [Hair: colour, length, how it is held, what has come loose].

Wearing exactly what they wear in the video: [each garment, with its wear]. [Nails, rings, glasses]. [Make-up: none, or what is left of yesterday's].

Even light from one large soft source, a soft shadow at the feet. Skin as it is, with pores, fine hair and marks. Cloth with creases and wear. Plain, slightly muted colour. No text, labels or logos.
```

## The ten blocks

Keep the order. Each block has one job.

| # | Block | Its job |
|---|---|---|
| 1 | The moment | Says this is life caught on a phone, and whose camera roll it is in |
| 2 | Place and time | A room, a city, a day, a month |
| 3 | The person | Name, age, which image they are, worn details |
| 4 | Who is filming | Who, from where, off camera, and the zoom they get wrong |
| 5 | The product | Each image, and what to keep |
| 6 | The room | An ordinary light and three untidy things. The background stays alive |
| 7 | The camera's mistakes | Late framing, one focus hunt with a cause, nobody posing |
| 8 | The sound | Room sounds, the voices, no music |
| 9 | The beats | Three timed blocks |
| 10 | The stop | It ends mid-life |

## The prompt

References route, 9:16, 15 seconds. For another length, keep three beats and stretch the middle one.

```text
[Fifteen] unplanned seconds of someone's evening, kept on a phone. The sort of clip [who is filming] would never post, with the close, exact feel of a good observational documentary.

[A room], [city], [day and time], [month].

[Name], [age], is the person in @Image[n]: the same face, skin, hair and clothes. That image is only for identity, so ignore its grey backdrop and its other views. [She/He] [where and how they sit or stand]. [Three worn details].

[Who is filming] films from [exact spot] and stays out of frame. Handheld. One zoom goes in a little too far and comes back.

[The product, and where it is]. Keep it exactly as in @Image[n]: [shape, colour, material]. [Each small detail]: keep it exactly as in @Image[n].

Light from [an ordinary lamp or window]. Around them: [three untidy things]. [One thing that moves or blinks by itself]. Leave the background alive. Bare, unretouched skin, loose hairs, cloth that has been washed many times.

The framing catches up with [her/him] a moment late. Focus hunts once, when [something comes close to the lens]. Nobody poses, presents or acts for the camera.

Sound recorded in the room: [three or four real sounds]. Two natural voices in [language], the nearer one louder because that person holds the phone. Lips match the words. No music, no narration. Each quoted line is said once, in this order, as if it just came to mind, with breaths and hesitation left in.

0-4 s: [One physical action]. [She/He] says "[a short wrong guess or a question]". [Who is filming] answers "[a few words]".
4-9 s: [The product does its one thing, and what is seen]. [She/He] goes quiet. "[one unfinished word]..."
9-15 s: [The detail comes close to the lens and catches the light]. [She/He] [an involuntary reaction], says "[a few words]" and [a gesture that reaches the person filming, so the phone shakes].

They are still in the middle of it when the recording stops. Real-time motion and ordinary exposure. No slow motion, titles, subtitles, logos or phone interface.
```

## Filling it well

- **Lines.** Three at most, short, and in the audience's language. The model speaks whatever is inside the quotes.
- **No sales words.** If a line would fit in an ad, cut it.
- **A cause for everything.** Focus hunts because the box came close. She laughs because he already was.
- **One surprise.** Something is not what they thought. Put it in the middle beat.
- **The last gesture touches the camera.** A shove, a hand over the lens, a reach for the phone.

## Start frame route

Use one approved still that already looks like a phone photo. A polished still gives a polished video.

- Leave out blocks 3 and 5. The still holds the person, the clothes and the product. Describing them again makes them drift.
- Open with: "The clip opens exactly on the start image: same person, clothes, place and light."
- Keep the face within about 45 degrees of the camera.
- Keep blocks 4, 6, 7, 8, 9 and 10. Name only worn details and objects the still already shows.

## When the clip plays on mute

Drop the lines and say nobody speaks. The face holds better. Keep the sound block: naming real sounds makes the movement more physical.
