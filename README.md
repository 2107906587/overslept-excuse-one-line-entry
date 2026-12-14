# The Funniest Excuse You Overslept With

> Sorry, Mr. Chen, my 8:57 alarm went off, I hit snooze once, and woke up to 14 missed calls and a finished meeting.

## About the entry

This is an apology that convicts the person giving it. It opens by naming Mr. Chen, so the reader immediately knows someone important was left waiting, then admits the smallest possible crime: one tap of the snooze button on an alarm that was already set dangerously late at 8:57. The comedy comes from the gap between that tiny action and its enormous result. Fourteen missed calls prove the whole office noticed, and the finished meeting at the end proves the morning carried on perfectly well without the speaker.

The line is written as a confession rather than a defence. There is no broken phone, no traffic, no mysterious illness, and no attempt to blame the alarm for doing its job. That honesty is what makes it sting. Everyone has made the same half-asleep bargain, promising themselves that a few more minutes will change nothing, and everyone knows the particular shame of waking up to evidence that the world has already moved on.

Ending on the finished meeting matters because it is the one detail that cannot be fixed with a callback or a coffee. The calls can be returned and the apology can be accepted, but the meeting is over, the decisions were made, and the empty chair has already said everything. The joke lands in that final, irreversible fact.

The rhythm was tightened in revision so the sentence reads as three quick admissions followed by one slow consequence. Each comma is a smaller confession than the clause after it, which mirrors how oversleeping excuses actually collapse in real life: first the alarm, then the snooze, then the phone full of missed calls, and only at the very end the admission that the thing you missed no longer exists to be missed. Nothing is added after that point, because any extra word would sound like the speaker was still trying to bargain with a meeting that has already adjourned.

## How to run

```bash
python3 main.py
cat /output/entry.txt
```

Running the program creates the `/output` directory if needed and writes the entry to `/output/entry.txt` in UTF-8, exactly as shown above, with no trailing newline.

## Why it works

Every verb in the sentence belongs to the speaker. He set the late alarm, he hit snooze, and he woke up after everything was over. Nobody else is blamed, which keeps the excuse self-deprecating instead of whiny and lets the audience laugh at a failure they recognise from their own mornings. The specific details do the persuading: 8:57 shows he was cutting it close before he even slept in, and 14 missed calls show exactly how long the office spent wondering where he was. By the time the finished meeting arrives in the final words, no further explanation could help him, so the sentence simply stops.

## Limits

- One line only.
- Character count: 114 characters (verified with Python `len()`), within the 120-character limit.
- The output file contains the entry and nothing else, with no trailing newline.
