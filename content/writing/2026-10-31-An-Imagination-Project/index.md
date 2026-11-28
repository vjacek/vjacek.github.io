---
title: "An Imagination Project"
date: 2026-10-31
draft: false
---

Imagination is the most powerful special effect humans will ever have.

Really great media knows this: _Jaws_ forgoes showing the shark itself for nearly the entire film while viewers get increasingly anxious. _Close Encounters of the Third Kind_ is a fantastic cerebral horror story where the aliens appear for a short sequence at the end. And in _Jurassic Park_ the dinosaurs are of course scary, but what's really terrifying is not knowing just how close they might be to finding your hiding spot.

Walt Disney knew this too, his best rides leveraged imagination in practical effects which are more impressive than what a digital "just use a screen" solution would result in.

This isn't exclusive to Spielberg and Disney either, the entire medium of books cause readers to invent our own fear, humor, joy, and awe out of words on a page.

And long before books, folklore told of monsters, heroes, and great adventures of the ages. These all hinge on the listener's ability to see the stories in their mind's eye, their imagination.

I wanted to use our unique ability to imagine the unknown as greater than it is, to create a Halloween decoration this year. As inspiration, I pulled from some of my earliest memories of computer games. These have stuck with me in such vivid detail exactly because the lens of childhood imagination I saw them through in the early 90's made them far larger than life.

<img src="monster-bash.png" alt="Monster Bash" style="max-width: 500px; width: 100%; height: auto;" />

<img src="cosmo.png" alt="Cosmo's Cosmic Adventure" style="max-width: 500px; width: 100%; height: auto;" />

And one more piece of inspiration, created longer ago but more recently experienced, comes from Disney's Haunted Mansion:

<img src="haunted-mansion.png" alt="Haunted Mansion" style="max-width: 500px; width: 100%; height: auto;" />

The image of blinking eyes hiding in the forest belonging to some unknown terror was incredibly scary at 8 years old, and I think remains just as impactful 30 years later. It relies on your imagination to construct the real fear.

So I built this.

<iframe width="560" height="315" src="https://youtube.com/shorts/uUomgHl-334?feature=share" frameborder="0" allowfullscreen></iframe>

[Watch on Youtube](https://youtube.com/shorts/uUomgHl-334?feature=share)

Maybe it's demons living in my bushes, or maybe my pack of pet wolves who have been transformed on Halloween Night. Or maybe it's a couple Arduino microcontrollers!

<img src="arduino.jpg" alt="Finished assembly" style="max-width: 500px; width: 100%; height: auto;" />

I've leveraged the imagination of everyone who sees my little display to conjure something much larger than life, and in person the effect is incredible.

Imagination also enabled another key element of the project: the ability to not care too much about fit and finish aesthetics. Since the entire idea is built upon darkness hiding everything except the blinking LED "eyes", I could choose to care about speed, ease, and price, instead of perfection, since perfection would never matter anyways.

Here's my circuit diagram:

<img src="circuit.jpg" alt="Circuit diagram" style="max-width: 500px; width: 100%; height: auto;" />

And the terribly impressive code running on it:

```
void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
  pinMode(12, OUTPUT);
  pinMode(10, OUTPUT);
}

void loop() {
  digitalWrite(12, HIGH);
  digitalWrite(10, HIGH);

  int eyes_open_for = random(5000, 10000);
  delay(eyes_open_for);

  digitalWrite(12, LOW);
  digitalWrite(10, LOW);
  int eyes_closed_for = random(1000, 3000);
  delay(eyes_closed_for);
}
```

I thought about taking a few hours to learn Fusion, Eagle, KiCad, or LaTeX+CircuiTikZ, but this project didn't call for any of that. It took me a whole 120 seconds to use symbols I already knew on the nearest pressed cellulose from [The Paper Mouse](https://www.thepapermouse.com/).

When building for the real world, separating getting the thing done from the indeed awesome, but project-killing idea of contributing to an open source package that can render circuit diagrams from markdown, is a real skill and strength.

The backbone is a paint stirrer spraypainted brown. The arduino and battery are hot-glued to it. The wiring is a huge mess, because _it doesn't matter_! Your _imagination_ is doing all the work here.
