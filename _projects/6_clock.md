---
layout: page
title: Digital Analog Clock
description: Digital and Analog clock display using basic HTML/CSS and JavaScript
img: assets/img/projects/clock_1.gif
importance: 3
category: fun
---

If as a child you spent a minute watching the movement of the second hand and spent time watching the movement of the minute or hour hand but then missed them because of distraction 😀 my project helps you haha!

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/clock_1.gif" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

### How It Works

Each hand (`#hourHand`, `#minuteHand`, `#secondHand`) acts as a rotating arm populated with multiple `.timeNumber` badges (**3** for hours, **5** for minutes, and **7** for seconds) so you can read the time along the sweep instead of waiting to catch a single pointer.

### Angle Math

Using the current local time $(H, M, S)$ from `new Date()`:

- **Hour hand:**
  - $\theta_H = (H \bmod 12) \cdot 30^\circ + 0.5^\circ \cdot M$
  - A full 12-hour cycle is $360^\circ$, so each hour spans $360^\circ / 12 = 30^\circ$, and each minute advances the hour arm by $30^\circ / 60 = 0.5^\circ$
- **Minute hand:**
  - $\theta_M = 6^\circ \cdot M$
  - Each minute steps $360^\circ / 60 = 6^\circ$ around the dial
- **Second hand:**
  - $\theta_S = 6^\circ \cdot S$
  - Each second steps $360^\circ / 60 = 6^\circ$

### Keeping the Numbers Upright

Rotating a parent hand rotates all of its children too. To keep each `.timeNumber` readable rather than sideways or upside down, `updateClock()` counter-rotates the child elements by the negative of their hand's angle:

{% raw %}

```javascript
const hourAngle = (hours % 12) * 30 + minutes * 0.5;
    const minuteAngle = minutes * 6;
    const secondAngle = seconds * 6;

    // Rotate the hands based on the angles calculated
    $("#hourHand").css("transform", `rotate(${hourAngle}deg)`).children(".timeNumber").html(hours).css("transform", `rotate(${-hourAngle}deg)`)
    $("#minuteHand").css("transform", `rotate(${minuteAngle}deg)`).children(".timeNumber").html(minutes).css("transform", `rotate(${-minuteAngle}deg)`)
    $("#secondHand").css("transform", `rotate(${secondAngle}deg)`).children(".timeNumber").html(seconds).css("transform", `rotate(${-secondAngle}deg)`)
}
```

{% endraw %}
