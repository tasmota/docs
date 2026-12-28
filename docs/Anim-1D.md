# LED Animations (Anim-1D)

!!! note "Requires `#define USE_BERRY_ANIM_1D` on ESP32. Not included in the precompiled firmware: you need to [compile your own build](Compile-your-build.md)"

!!! info "Experimental. Available in the `development` branch, after release 16.1.0"

Anim-1D is a small language for animations on addressable LED strips (WS2812, SK6812...). A program is transpiled to [Berry](Berry.md) code, which runs on the device. It replaces the [Berry Animation Framework](Berry-Animation.md), which is **deprecated**.

[![LED Anim-1D Studio](_media/anim_1d/studio.png)](https://ota.tasmota.com/led/ledstudio.html){target=_blank}

## Try it in your browser

**[Open the LED Anim-1D Studio](https://ota.tasmota.com/led/ledstudio.html){target=_blank}**: no device needed. It runs the Berry interpreter in your browser, plays each effect on a simulated strip, has sliders and palettes to adjust them, and shows both the program and the generated Berry code.

See all effects in the [gallery](#gallery) below.

## Gallery

<!-- gallery:start (scripts/render-previews.py) -->

The first 6 seconds of each of the 109 effects on 30 LEDs. Click one to open it in the studio, in a new tab.

<style>
.anim-gallery p { display: grid; grid-template-columns: repeat(auto-fill, minmax(5rem, 1fr)); gap: .25rem .3rem; margin: .3rem 0; }
.md-typeset .anim-gallery a { display: flex; flex-direction: column; font-size: .7rem; line-height: 1.3; text-align: center; color: #000; }
[data-md-color-scheme=slate] .md-typeset .anim-gallery a { color: #fff; }
.md-typeset .anim-gallery img { width: 100%; height: auto; }
</style>

### Featured

<div class="anim-gallery" markdown>

[![Fire from both ends](_media/anim_1d/fire_both_ends.webp){width=240 height=54 loading=lazy}Fire from both ends](https://ota.tasmota.com/led/ledstudio.html?example=fire_both_ends "Two Fire2012 flames that burn toward the middle, for a strip around a frame"){target=_blank}
[![Fire2012](_media/anim_1d/fire2012.webp){width=240 height=54 loading=lazy}Fire2012](https://ota.tasmota.com/led/ledstudio.html?example=fire2012 "The classic FastLED fire simulation, step for step, with embers at the base"){target=_blank}
[![Northern lights](_media/anim_1d/northern_lights.webp){width=240 height=54 loading=lazy}Northern lights](https://ota.tasmota.com/led/ledstudio.html?example=northern_lights "Slow green curtains with violet edges, and now and then a brighter streak"){target=_blank}
[![Pacifica](_media/anim_1d/pacifica.webp){width=240 height=54 loading=lazy}Pacifica](https://ota.tasmota.com/led/ledstudio.html?example=pacifica "Gentle blue-green ocean waves (after the FastLED effect by Mark Kriegsman and Mary Corey March)"){target=_blank}
[![Juggle](_media/anim_1d/juggle.webp){width=240 height=54 loading=lazy}Juggle](https://ota.tasmota.com/led/ledstudio.html?example=juggle "Dots of different colors swing at different speeds and weave in and out of step (after FastLED)"){target=_blank}
[![Fireworks](_media/anim_1d/fireworks.webp){width=240 height=54 loading=lazy}Fireworks](https://ota.tasmota.com/led/ledstudio.html?example=fireworks "Rockets climb, burst into a shower of colored sparks and fade"){target=_blank}
[![Dinner warm glow](_media/anim_1d/dinner_warm_glow.webp){width=240 height=54 loading=lazy}Dinner warm glow](https://ota.tasmota.com/led/ledstudio.html?example=dinner_warm_glow "A lava lamp for a dinner with friends, golden and red blobs wandering over red and amber"){target=_blank}
[![Twinkle fox](_media/anim_1d/twinkle_fox.webp){width=240 height=54 loading=lazy}Twinkle fox](https://ota.tasmota.com/led/ledstudio.html?example=twinkle_fox "Colored lights that swell and fade, each at its own moment, in jewel colors or warmer ones (after FastLED TwinkleFox)"){target=_blank}
[![Meteor shower](_media/anim_1d/meteor_shower.webp){width=240 height=54 loading=lazy}Meteor shower](https://ota.tasmota.com/led/ledstudio.html?example=meteor_shower "Meteors of different speeds cross the strip, leaving a trail that crumbles"){target=_blank}
[![Thunderstorm](_media/anim_1d/thunderstorm.webp){width=240 height=54 loading=lazy}Thunderstorm](https://ota.tasmota.com/led/ledstudio.html?example=thunderstorm "Dark drifting clouds, and lightning that strikes somewhere and flickers"){target=_blank}
[![Pride](_media/anim_1d/pride.webp){width=240 height=54 loading=lazy}Pride](https://ota.tasmota.com/led/ledstudio.html?example=pride "A rainbow that drifts while waves of brightness run through it (after FastLED Pride2015)"){target=_blank}
[![Tide](_media/anim_1d/tide.webp){width=240 height=54 loading=lazy}Tide](https://ota.tasmota.com/led/ledstudio.html?example=tide "The sea runs up the sand and back, leaving it wet"){target=_blank}
[![Stacker](_media/anim_1d/stacker.webp){width=240 height=54 loading=lazy}Stacker](https://ota.tasmota.com/led/ledstudio.html?example=stacker "Blocks slide down the strip and pile up; a full pile slides out as a whole (after WLED Tetrix)"){target=_blank}
[![Hyperspace](_media/anim_1d/hyperspace.webp){width=240 height=54 loading=lazy}Hyperspace](https://ota.tasmota.com/led/ledstudio.html?example=hyperspace "Distant stars appear at the center and stretch into streaks as they rush past either end"){target=_blank}

</div>

### Classics

<div class="anim-gallery" markdown>

[![Alternate](_media/anim_1d/alternate.webp){width=240 height=54 loading=lazy}Alternate](https://ota.tasmota.com/led/ledstudio.html?example=alternate "Two colors on every other LED, swapping places"){target=_blank}
[![Blink](_media/anim_1d/blink.webp){width=240 height=54 loading=lazy}Blink](https://ota.tasmota.com/led/ledstudio.html?example=blink "One color, on and off. With the option cycle, each blink takes the next color of a palette"){target=_blank}
[![Breathe](_media/anim_1d/breathe.webp){width=240 height=54 loading=lazy}Breathe](https://ota.tasmota.com/led/ledstudio.html?example=breathe "One color, brighter and dimmer like a slow breath"){target=_blank}
[![Color bands](_media/anim_1d/color_bands.webp){width=240 height=54 loading=lazy}Color bands](https://ota.tasmota.com/led/ledstudio.html?example=color_bands "The colors of a palette side by side, turning slowly around the strip"){target=_blank}
[![Color fade](_media/anim_1d/color_fade.webp){width=240 height=54 loading=lazy}Color fade](https://ota.tasmota.com/led/ledstudio.html?example=color_fade "The whole strip glides slowly through the colors of a palette"){target=_blank}
[![Color jump](_media/anim_1d/color_jump.webp){width=240 height=54 loading=lazy}Color jump](https://ota.tasmota.com/led/ledstudio.html?example=color_jump "The whole strip jumps from one color of a palette to the next"){target=_blank}
[![Color loop](_media/anim_1d/color_loop.webp){width=240 height=54 loading=lazy}Color loop](https://ota.tasmota.com/led/ledstudio.html?example=color_loop "The whole strip goes slowly through all the colors"){target=_blank}
[![Color wipe](_media/anim_1d/wipe.webp){width=240 height=54 loading=lazy}Color wipe](https://ota.tasmota.com/led/ledstudio.html?example=wipe "The strip fills from the start, again and again. With the option cycle, each pass takes the next color of a palette"){target=_blank}
[![Fill and empty](_media/anim_1d/fill_and_empty.webp){width=240 height=54 loading=lazy}Fill and empty](https://ota.tasmota.com/led/ledstudio.html?example=fill_and_empty "The color fills the strip from the start, then leaves it the same way. With the option cycle, each round takes the next color of a palette"){target=_blank}
[![Rainbow](_media/anim_1d/rainbow.webp){width=240 height=54 loading=lazy}Rainbow](https://ota.tasmota.com/led/ledstudio.html?example=rainbow "All the colors, scrolling toward the end of the strip"){target=_blank}
[![Random wipes](_media/anim_1d/wipe_colors.webp){width=240 height=54 loading=lazy}Random wipes](https://ota.tasmota.com/led/ledstudio.html?example=wipe_colors "Each wipe covers the strip with a new random color"){target=_blank}
[![Solid](_media/anim_1d/solid.webp){width=240 height=54 loading=lazy}Solid](https://ota.tasmota.com/led/ledstudio.html?example=solid "One color of your choice"){target=_blank}
[![Strobe](_media/anim_1d/strobe.webp){width=240 height=54 loading=lazy}Strobe](https://ota.tasmota.com/led/ledstudio.html?example=strobe "Short flashes"){target=_blank}
[![Sweep](_media/anim_1d/sweep.webp){width=240 height=54 loading=lazy}Sweep](https://ota.tasmota.com/led/ledstudio.html?example=sweep "One color spreads over the other, then gives the strip back"){target=_blank}
[![Theater chase](_media/anim_1d/chase.webp){width=240 height=54 loading=lazy}Theater chase](https://ota.tasmota.com/led/ledstudio.html?example=chase "3 LEDs on, 3 off, moving to the end"){target=_blank}
[![Wipe from the center](_media/anim_1d/wipe_center.webp){width=240 height=54 loading=lazy}Wipe from the center](https://ota.tasmota.com/led/ledstudio.html?example=wipe_center "The color opens from the middle to both ends, again and again. With the option cycle, each pass takes the next color of a palette"){target=_blank}
[![Wipe from the end](_media/anim_1d/wipe_reverse.webp){width=240 height=54 loading=lazy}Wipe from the end](https://ota.tasmota.com/led/ledstudio.html?example=wipe_reverse "The color takes the strip from the last LED to the first, again and again. With the option cycle, each pass takes the next color of a palette"){target=_blank}
[![Wipe to the center](_media/anim_1d/wipe_inward.webp){width=240 height=54 loading=lazy}Wipe to the center](https://ota.tasmota.com/led/ledstudio.html?example=wipe_inward "The color comes in from both ends and meets in the middle. With the option cycle, each pass takes the next color of a palette"){target=_blank}

</div>

### Fire and warm light

<div class="anim-gallery" markdown>

[![Fire from both ends](_media/anim_1d/fire_both_ends.webp){width=240 height=54 loading=lazy}Fire from both ends](https://ota.tasmota.com/led/ledstudio.html?example=fire_both_ends "Two Fire2012 flames that burn toward the middle, for a strip around a frame"){target=_blank}
[![Fire2012](_media/anim_1d/fire2012.webp){width=240 height=54 loading=lazy}Fire2012](https://ota.tasmota.com/led/ledstudio.html?example=fire2012 "The classic FastLED fire simulation, step for step, with embers at the base"){target=_blank}
[![Dinner warm glow](_media/anim_1d/dinner_warm_glow.webp){width=240 height=54 loading=lazy}Dinner warm glow](https://ota.tasmota.com/led/ledstudio.html?example=dinner_warm_glow "A lava lamp for a dinner with friends, golden and red blobs wandering over red and amber"){target=_blank}
[![Blue fire](_media/anim_1d/blue_fire.webp){width=240 height=54 loading=lazy}Blue fire](https://ota.tasmota.com/led/ledstudio.html?example=blue_fire "The Fire2012 simulation with the colors of a gas flame"){target=_blank}
[![Candle](_media/anim_1d/candle.webp){width=240 height=54 loading=lazy}Candle](https://ota.tasmota.com/led/ledstudio.html?example=candle "Warm color with a random flicker"){target=_blank}
[![Candles](_media/anim_1d/candles.webp){width=240 height=54 loading=lazy}Candles](https://ota.tasmota.com/led/ledstudio.html?example=candles "A row of small flames, each one flickering on its own"){target=_blank}
[![Embers](_media/anim_1d/embers.webp){width=240 height=54 loading=lazy}Embers](https://ota.tasmota.com/led/ledstudio.html?example=embers "A bed of coals that glows unevenly, with a spark now and then"){target=_blank}
[![Fire](_media/anim_1d/fire.webp){width=240 height=54 loading=lazy}Fire](https://ota.tasmota.com/led/ledstudio.html?example=fire "Heat rises from the start of the strip, spreads and cools (less cooling = taller flames)"){target=_blank}
[![Fireside](_media/anim_1d/fireside.webp){width=240 height=54 loading=lazy}Fireside](https://ota.tasmota.com/led/ledstudio.html?example=fireside "The glow of a fire on a wall, without the flames"){target=_blank}
[![Lava flow](_media/anim_1d/lava_flow.webp){width=240 height=54 loading=lazy}Lava flow](https://ota.tasmota.com/led/ledstudio.html?example=lava_flow "Molten rock creeping along the strip under a dark crust"){target=_blank}
[![Lava lamp](_media/anim_1d/lava_lamp.webp){width=240 height=54 loading=lazy}Lava lamp](https://ota.tasmota.com/led/ledstudio.html?example=lava_lamp "Slow random blobs with soft edges over a sloshing background"){target=_blank}

</div>

### Water, sky and nature

<div class="anim-gallery" markdown>

[![Northern lights](_media/anim_1d/northern_lights.webp){width=240 height=54 loading=lazy}Northern lights](https://ota.tasmota.com/led/ledstudio.html?example=northern_lights "Slow green curtains with violet edges, and now and then a brighter streak"){target=_blank}
[![Pacifica](_media/anim_1d/pacifica.webp){width=240 height=54 loading=lazy}Pacifica](https://ota.tasmota.com/led/ledstudio.html?example=pacifica "Gentle blue-green ocean waves (after the FastLED effect by Mark Kriegsman and Mary Corey March)"){target=_blank}
[![Thunderstorm](_media/anim_1d/thunderstorm.webp){width=240 height=54 loading=lazy}Thunderstorm](https://ota.tasmota.com/led/ledstudio.html?example=thunderstorm "Dark drifting clouds, and lightning that strikes somewhere and flickers"){target=_blank}
[![Tide](_media/anim_1d/tide.webp){width=240 height=54 loading=lazy}Tide](https://ota.tasmota.com/led/ledstudio.html?example=tide "The sea runs up the sand and back, leaving it wet"){target=_blank}
[![Deep sea](_media/anim_1d/deep_sea.webp){width=240 height=54 loading=lazy}Deep sea](https://ota.tasmota.com/led/ledstudio.html?example=deep_sea "Glows of living light appear in the dark water, spread and fade"){target=_blank}
[![Drip](_media/anim_1d/drip.webp){width=240 height=54 loading=lazy}Drip](https://ota.tasmota.com/led/ledstudio.html?example=drip "A bead swells at the first LED, falls into a pool and throws two droplets back up (after WLED Drip)"){target=_blank}
[![Fireflies](_media/anim_1d/fireflies.webp){width=240 height=54 loading=lazy}Fireflies](https://ota.tasmota.com/led/ledstudio.html?example=fireflies "A few small lights wander in the dark and glow in turn"){target=_blank}
[![Forest](_media/anim_1d/forest.webp){width=240 height=54 loading=lazy}Forest](https://ota.tasmota.com/led/ledstudio.html?example=forest "Leaves moving in the breeze, with spots of sunlight coming through"){target=_blank}
[![Ocean](_media/anim_1d/ocean.webp){width=240 height=54 loading=lazy}Ocean](https://ota.tasmota.com/led/ledstudio.html?example=ocean "Slow blue noise with a layer of white foam"){target=_blank}
[![Rain](_media/anim_1d/rain.webp){width=240 height=54 loading=lazy}Rain](https://ota.tasmota.com/led/ledstudio.html?example=rain "Drops run along the strip, the near ones fast and bright, the far ones slow and dim"){target=_blank}
[![Ripples](_media/anim_1d/ripples.webp){width=240 height=54 loading=lazy}Ripples](https://ota.tasmota.com/led/ledstudio.html?example=ripples "Drops fall on still water, each one sending a ring to both sides"){target=_blank}
[![Snow](_media/anim_1d/snow.webp){width=240 height=54 loading=lazy}Snow](https://ota.tasmota.com/led/ledstudio.html?example=snow "Flakes drift slowly along the strip, the near ones faster than the far ones"){target=_blank}
[![Starry night](_media/anim_1d/starry_night.webp){width=240 height=54 loading=lazy}Starry night](https://ota.tasmota.com/led/ledstudio.html?example=starry_night "Twinkling stars, and a shooting star from time to time"){target=_blank}
[![Summer sky](_media/anim_1d/summer_sky.webp){width=240 height=54 loading=lazy}Summer sky](https://ota.tasmota.com/led/ledstudio.html?example=summer_sky "White clouds drift across the blue"){target=_blank}
[![Sunrise](_media/anim_1d/sunrise.webp){width=240 height=54 loading=lazy}Sunrise](https://ota.tasmota.com/led/ledstudio.html?example=sunrise "The whole strip goes from black to warm white in 20 seconds"){target=_blank}
[![Sunset](_media/anim_1d/sunset.webp){width=240 height=54 loading=lazy}Sunset](https://ota.tasmota.com/led/ledstudio.html?example=sunset "Daylight turns orange, then red, night falls and the first stars come out"){target=_blank}
[![Waterfall](_media/anim_1d/waterfall.webp){width=240 height=54 loading=lazy}Waterfall](https://ota.tasmota.com/led/ledstudio.html?example=waterfall "Water rushing to the end of the strip, where it lands in a spray"){target=_blank}

</div>

### Comets and chases

<div class="anim-gallery" markdown>

[![Juggle](_media/anim_1d/juggle.webp){width=240 height=54 loading=lazy}Juggle](https://ota.tasmota.com/led/ledstudio.html?example=juggle "Dots of different colors swing at different speeds and weave in and out of step (after FastLED)"){target=_blank}
[![Meteor shower](_media/anim_1d/meteor_shower.webp){width=240 height=54 loading=lazy}Meteor shower](https://ota.tasmota.com/led/ledstudio.html?example=meteor_shower "Meteors of different speeds cross the strip, leaving a trail that crumbles"){target=_blank}
[![Stacker](_media/anim_1d/stacker.webp){width=240 height=54 loading=lazy}Stacker](https://ota.tasmota.com/led/ledstudio.html?example=stacker "Blocks slide down the strip and pile up; a full pile slides out as a whole (after WLED Tetrix)"){target=_blank}
[![Hyperspace](_media/anim_1d/hyperspace.webp){width=240 height=54 loading=lazy}Hyperspace](https://ota.tasmota.com/led/ledstudio.html?example=hyperspace "Distant stars appear at the center and stretch into streaks as they rush past either end"){target=_blank}
[![Android](_media/anim_1d/android.webp){width=240 height=54 loading=lazy}Android](https://ota.tasmota.com/led/ledstudio.html?example=android "A section that grows and shrinks while it runs around the strip (after WLED)"){target=_blank}
[![Bouncing balls](_media/anim_1d/bouncing_balls.webp){width=240 height=54 loading=lazy}Bouncing balls](https://ota.tasmota.com/led/ledstudio.html?example=bouncing_balls "A few particles with gravity"){target=_blank}
[![Collision](_media/anim_1d/collision.webp){width=240 height=54 loading=lazy}Collision](https://ota.tasmota.com/led/ledstudio.html?example=collision "Two comets of random colors run at each other and meet somewhere. It ends in a flash, a shower of sparks, a bounce, a fusion or a crossing"){target=_blank}
[![Comet](_media/anim_1d/comet.webp){width=240 height=54 loading=lazy}Comet](https://ota.tasmota.com/led/ledstudio.html?example=comet "A moving dot with a smooth fading trail"){target=_blank}
[![Dual scanner](_media/anim_1d/dual_scanner.webp){width=240 height=54 loading=lazy}Dual scanner](https://ota.tasmota.com/led/ledstudio.html?example=dual_scanner "Two eyes of different colors that cross each other"){target=_blank}
[![KITT](_media/anim_1d/kitt.webp){width=240 height=54 loading=lazy}KITT](https://ota.tasmota.com/led/ledstudio.html?example=kitt "A red eye with a fading tail, going back and forth as on the car of Knight Rider"){target=_blank}
[![Larson scanner](_media/anim_1d/scanner.webp){width=240 height=54 loading=lazy}Larson scanner](https://ota.tasmota.com/led/ledstudio.html?example=scanner "A soft red eye sweeping back and forth"){target=_blank}
[![Lighthouse](_media/anim_1d/lighthouse.webp){width=240 height=54 loading=lazy}Lighthouse](https://ota.tasmota.com/led/ledstudio.html?example=lighthouse "A narrow beam that turns around the strip"){target=_blank}
[![Marquee](_media/anim_1d/marquee.webp){width=240 height=54 loading=lazy}Marquee](https://ota.tasmota.com/led/ledstudio.html?example=marquee "The bulbs of a theater sign, stepping one LED at a time"){target=_blank}
[![Meteor](_media/anim_1d/meteor.webp){width=240 height=54 loading=lazy}Meteor](https://ota.tasmota.com/led/ledstudio.html?example=meteor "A bright head with a trail that decays unevenly"){target=_blank}
[![Newton's cradle](_media/anim_1d/newtons_cradle.webp){width=240 height=54 loading=lazy}Newton's cradle](https://ota.tasmota.com/led/ledstudio.html?example=newtons_cradle "Five polished balls pass a blow from one end of the row to the other"){target=_blank}
[![Night train](_media/anim_1d/night_train.webp){width=240 height=54 loading=lazy}Night train](https://ota.tasmota.com/led/ledstudio.html?example=night_train "White headlights and amber windows glide into a station, the doors light up, then the red tail lamp slips away"){target=_blank}
[![Radar](_media/anim_1d/radar.webp){width=240 height=54 loading=lazy}Radar](https://ota.tasmota.com/led/ledstudio.html?example=radar "A sweep with an afterglow, and blips that light up when it passes over them"){target=_blank}
[![Rainbow chase](_media/anim_1d/rainbow_chase.webp){width=240 height=54 loading=lazy}Rainbow chase](https://ota.tasmota.com/led/ledstudio.html?example=rainbow_chase "A theater chase in the colors of a scrolling rainbow"){target=_blank}
[![Running lights](_media/anim_1d/running_lights.webp){width=240 height=54 loading=lazy}Running lights](https://ota.tasmota.com/led/ledstudio.html?example=running_lights "Smooth waves of light running to the end of the strip"){target=_blank}
[![Sinelon](_media/anim_1d/sinelon.webp){width=240 height=54 loading=lazy}Sinelon](https://ota.tasmota.com/led/ledstudio.html?example=sinelon "A dot swings from end to end and its trail slowly changes color (after FastLED)"){target=_blank}
[![Snake](_media/anim_1d/snake.webp){width=240 height=54 loading=lazy}Snake](https://ota.tasmota.com/led/ledstudio.html?example=snake "It goes for the red food, eats it and grows, until it is too long for the strip"){target=_blank}

</div>

### Colors and gradients

<div class="anim-gallery" markdown>

[![Pride](_media/anim_1d/pride.webp){width=240 height=54 loading=lazy}Pride](https://ota.tasmota.com/led/ledstudio.html?example=pride "A rainbow that drifts while waves of brightness run through it (after FastLED Pride2015)"){target=_blank}
[![Chromatic sort](_media/anim_1d/chromatic_sort.webp){width=240 height=54 loading=lazy}Chromatic sort](https://ota.tasmota.com/led/ledstudio.html?example=chromatic_sort "Neighboring beads trade places one pair at a time until their colors form a gradient"){target=_blank}
[![Duo](_media/anim_1d/duo.webp){width=240 height=54 loading=lazy}Duo](https://ota.tasmota.com/led/ledstudio.html?example=duo "Two colors of your choice, flowing into each other"){target=_blank}
[![Gradient](_media/anim_1d/gradient.webp){width=240 height=54 loading=lazy}Gradient](https://ota.tasmota.com/led/ledstudio.html?example=gradient "One color at the start of the strip, another at the end"){target=_blank}
[![Moiré silk](_media/anim_1d/moire_silk.webp){width=240 height=54 loading=lazy}Moiré silk](https://ota.tasmota.com/led/ledstudio.html?example=moire_silk "Two combs of colored light slide past each other and a bright fold travels through the weave"){target=_blank}
[![Opal](_media/anim_1d/opal.webp){width=240 height=54 loading=lazy}Opal](https://ota.tasmota.com/led/ledstudio.html?example=opal "Pale colors that shift like the inside of a shell"){target=_blank}
[![Pastel](_media/anim_1d/pastel.webp){width=240 height=54 loading=lazy}Pastel](https://ota.tasmota.com/led/ledstudio.html?example=pastel "Soft candy colors that melt slowly into each other"){target=_blank}
[![Plasma](_media/anim_1d/plasma.webp){width=240 height=54 loading=lazy}Plasma](https://ota.tasmota.com/led/ledstudio.html?example=plasma "Two sine waves of different lengths moving in opposite directions"){target=_blank}
[![Synthwave](_media/anim_1d/synthwave.webp){width=240 height=54 loading=lazy}Synthwave](https://ota.tasmota.com/led/ledstudio.html?example=synthwave "Pink, violet and cyan neon, with lines of light running through"){target=_blank}

</div>

### Sparkles

<div class="anim-gallery" markdown>

[![Twinkle fox](_media/anim_1d/twinkle_fox.webp){width=240 height=54 loading=lazy}Twinkle fox](https://ota.tasmota.com/led/ledstudio.html?example=twinkle_fox "Colored lights that swell and fade, each at its own moment, in jewel colors or warmer ones (after FastLED TwinkleFox)"){target=_blank}
[![Confetti](_media/anim_1d/confetti.webp){width=240 height=54 loading=lazy}Confetti](https://ota.tasmota.com/led/ledstudio.html?example=confetti "Specks of random colors that light up and fade (after FastLED)"){target=_blank}
[![Dissolve](_media/anim_1d/dissolve.webp){width=240 height=54 loading=lazy}Dissolve](https://ota.tasmota.com/led/ledstudio.html?example=dissolve "A color takes the strip one random LED at a time, then leaves it the same way"){target=_blank}
[![Fairy lights](_media/anim_1d/fairy_lights.webp){width=240 height=54 loading=lazy}Fairy lights](https://ota.tasmota.com/led/ledstudio.html?example=fairy_lights "A string of warm bulbs, each one glowing at its own pace"){target=_blank}
[![Fractal bloom](_media/anim_1d/fractal_bloom.webp){width=240 height=54 loading=lazy}Fractal bloom](https://ota.tasmota.com/led/ledstudio.html?example=fractal_bloom "A single spark splits into mirrored branches, drawing Sierpinski triangles in the timeline"){target=_blank}
[![Glitter](_media/anim_1d/glitter.webp){width=240 height=54 loading=lazy}Glitter](https://ota.tasmota.com/led/ledstudio.html?example=glitter "A scrolling rainbow with white glitter on top (after FastLED)"){target=_blank}
[![Gold shimmer](_media/anim_1d/gold_shimmer.webp){width=240 height=54 loading=lazy}Gold shimmer](https://ota.tasmota.com/led/ledstudio.html?example=gold_shimmer "Gold that catches the light"){target=_blank}
[![Matrix](_media/anim_1d/matrix.webp){width=240 height=54 loading=lazy}Matrix](https://ota.tasmota.com/led/ledstudio.html?example=matrix "Green digital rain running down the strip"){target=_blank}
[![Sparkle](_media/anim_1d/sparkle.webp){width=240 height=54 loading=lazy}Sparkle](https://ota.tasmota.com/led/ledstudio.html?example=sparkle "Single LEDs flash over a quiet color"){target=_blank}
[![Twinkle](_media/anim_1d/twinkle.webp){width=240 height=54 loading=lazy}Twinkle](https://ota.tasmota.com/led/ledstudio.html?example=twinkle "Random stars that light up and fade on a dark blue sky"){target=_blank}

</div>

### Party and seasons

<div class="anim-gallery" markdown>

[![Fireworks](_media/anim_1d/fireworks.webp){width=240 height=54 loading=lazy}Fireworks](https://ota.tasmota.com/led/ledstudio.html?example=fireworks "Rockets climb, burst into a shower of colored sparks and fade"){target=_blank}
[![BPM](_media/anim_1d/bpm.webp){width=240 height=54 loading=lazy}BPM](https://ota.tasmota.com/led/ledstudio.html?example=bpm "Stripes of party colors that swing to a beat (after FastLED)"){target=_blank}
[![Candy cane](_media/anim_1d/candy_cane.webp){width=240 height=54 loading=lazy}Candy cane](https://ota.tasmota.com/led/ledstudio.html?example=candy_cane "Red and white stripes that turn slowly"){target=_blank}
[![Champagne](_media/anim_1d/champagne.webp){width=240 height=54 loading=lazy}Champagne](https://ota.tasmota.com/led/ledstudio.html?example=champagne "Golden, with fine bubbles rising"){target=_blank}
[![Christmas lights](_media/anim_1d/christmas_lights.webp){width=240 height=54 loading=lazy}Christmas lights](https://ota.tasmota.com/led/ledstudio.html?example=christmas_lights "A string of red, green, blue and amber bulbs, each glowing at its own pace"){target=_blank}
[![Disco](_media/anim_1d/disco.webp){width=240 height=54 loading=lazy}Disco](https://ota.tasmota.com/led/ledstudio.html?example=disco "Colored spots that jump to another place on every beat"){target=_blank}
[![Halloween](_media/anim_1d/halloween.webp){width=240 height=54 loading=lazy}Halloween](https://ota.tasmota.com/led/ledstudio.html?example=halloween "In a dim purple fog, pairs of eyes open, stare, blink and vanish"){target=_blank}
[![Heartbeat](_media/anim_1d/heartbeat.webp){width=240 height=54 loading=lazy}Heartbeat](https://ota.tasmota.com/led/ledstudio.html?example=heartbeat "Two beats and a rest"){target=_blank}
[![Playlist](_media/anim_1d/playlist.webp){width=240 height=54 loading=lazy}Playlist](https://ota.tasmota.com/led/ledstudio.html?example=playlist "Four effects in turn, each one fading into the next"){target=_blank}
[![Police lights](_media/anim_1d/police.webp){width=240 height=54 loading=lazy}Police lights](https://ota.tasmota.com/led/ledstudio.html?example=police "Red and blue halves alternating"){target=_blank}
[![Show](_media/anim_1d/show.webp){width=240 height=54 loading=lazy}Show](https://ota.tasmota.com/led/ledstudio.html?example=show "A sequence that cross-fades between two colors, then gives three pulses, in a loop"){target=_blank}
[![Tricolor](_media/anim_1d/tricolor.webp){width=240 height=54 loading=lazy}Tricolor](https://ota.tasmota.com/led/ledstudio.html?example=tricolor "Three colors of your choice side by side, waving gently"){target=_blank}
[![VU meter](_media/anim_1d/vu_meter.webp){width=240 height=54 loading=lazy}VU meter](https://ota.tasmota.com/led/ledstudio.html?example=vu_meter "A level with a peak marker that falls slowly. Random here; on a device, feed it with input('volume')"){target=_blank}

</div>

### Home and status

<div class="anim-gallery" markdown>

[![Alarm](_media/anim_1d/alarm.webp){width=240 height=54 loading=lazy}Alarm](https://ota.tasmota.com/led/ledstudio.html?example=alarm "Red stripes run from the middle to both ends, over a red that pulses"){target=_blank}
[![Charging](_media/anim_1d/charging.webp){width=240 height=54 loading=lazy}Charging](https://ota.tasmota.com/led/ledstudio.html?example=charging "A battery level, with a pulse that runs up to it"){target=_blank}
[![Doorbell](_media/anim_1d/doorbell.webp){width=240 height=54 loading=lazy}Doorbell](https://ota.tasmota.com/led/ledstudio.html?example=doorbell "Two chimes, each one a wave that runs from the middle to both ends"){target=_blank}
[![Gauge](_media/anim_1d/gauge.webp){width=240 height=54 loading=lazy}Gauge](https://ota.tasmota.com/led/ledstudio.html?example=gauge "Shows a value from 0 to 100% on a scale from blue to red. Set `level` from a rule or from Berry"){target=_blank}
[![Night light](_media/anim_1d/night_light.webp){width=240 height=54 loading=lazy}Night light](https://ota.tasmota.com/led/ledstudio.html?example=night_light "A dim warm glow that breathes very slowly"){target=_blank}
[![Notification](_media/anim_1d/notification.webp){width=240 height=54 loading=lazy}Notification](https://ota.tasmota.com/led/ledstudio.html?example=notification "Two soft pulses that open from the middle, then a pause"){target=_blank}
[![Staircase](_media/anim_1d/staircase.webp){width=240 height=54 loading=lazy}Staircase](https://ota.tasmota.com/led/ledstudio.html?example=staircase "The light walks along the strip, stays, then goes off the same way"){target=_blank}
[![Timer](_media/anim_1d/timer.webp){width=240 height=54 loading=lazy}Timer](https://ota.tasmota.com/led/ledstudio.html?example=timer "The strip fills up in a given time, then flashes. A kitchen timer"){target=_blank}
[![Traffic light](_media/anim_1d/traffic_light.webp){width=240 height=54 loading=lazy}Traffic light](https://ota.tasmota.com/led/ledstudio.html?example=traffic_light "Green, amber and red in turn, each on its third of the strip"){target=_blank}
[![White](_media/anim_1d/white.webp){width=240 height=54 loading=lazy}White](https://ota.tasmota.com/led/ledstudio.html?example=white "A steady light, from cool daylight to warm white"){target=_blank}

</div>

<!-- gallery:end -->

## Firmware options

Add the options to `user_config_override.h`. They need `USE_BERRY` and `USE_WS2812`.

Option|Flash|Description
:---|:---|:---
`#define USE_BERRY_ANIM_1D`|about 20 KB|The engine and its native kernels: what a transpiled program needs to run
`#define USE_BERRY_ANIM_1D_DSL`|about 37 KB more|The transpiler and its web page, to write programs on the device. It has no effect without the first option

Without `USE_BERRY_ANIM_1D_DSL`, transpile elsewhere (for instance in the studio) and copy the generated Berry code to the device.

## Run a program

Where|How
:---|:---
Web interface of the device|**Tools**, then **LED Anim-1D Editor**: paste the program and press **Transpile & Run**. **Stop Animation** stops it
Studio opened from the device|On the editor page, press **Open LED Anim-1D Studio**. In the studio, the button **Send to** your device sends the program back and runs it
[Berry](Berry.md) console or script|`import anim_1d_dsl` then `compile(anim_1d_dsl.transpile(source))()`

Starting a program stops the previous one.

On the strip of the Tasmota light (GPIO `WS2812 - 1`), a program selects the light scheme that leaves the strip to Berry, follows `Dimmer`, and pauses on `Power OFF`.

!!! warning
    The studio is a web page outside of the device, by default `https://ota.tasmota.com/led/ledstudio.html`. While your device page has it open, whoever controls that address can run Berry code on the device. Set a web password, and define `BERRY_ANIM_1D_STUDIO_URL` in `user_config_override.h` if you host your own copy.

## Keep a program on the device

A program started with **Transpile & Run**, or sent by the studio, is saved in a file and starts again after a restart. The name of the file says on which strip it runs:

File|Strip
:---|:---
`anim_1d.be`|`WS2812 - 1`, with the number of LEDs of `Pixels`
`anim_1d_ch2_60.be`|`WS2812 - 2` with 60 LEDs (`ch3` for `WS2812 - 3`, and so on)

**Stop Animation** removes the file. On a firmware without the transpiler, copy the generated Berry code to the device as `/anim_1d.be`.

## The language in a few examples

A program says what one frame looks like, and the engine computes that frame again and again, up to 50 times per second. Every quantity has a unit: `2s`, `3px`, `50%`.

A breathing light:

```
anim breathe {
  draw 0xFF2000 * sin(saw(4s), 15%, 100%)
}

run breathe
```

A rainbow that moves along the strip:

```
palette colors = [0xFF0000, 0xFFFF00, 0x00FF00, 0x00FFFF, 0x0000FF, 0xFF00FF, 0xFF0000]

anim flow {
  draw colors[x - saw(5s)]
}

run flow
```

A comet with a fading trail:

```
anim comet {
  field trail
  every 20ms { trail = trail * 85% }
  trail = max(trail, blob(saw(3s, len), 1px, 1px))
  draw 0x00C0FF * trail
}

run comet
```

## Documentation

The reference documentation is in the Tasmota repository, next to the library:

- [Quick Start](https://github.com/arendst/Tasmota/blob/development/lib/libesp32/berry_anim_1d/docs/Quick_Start.md){target=_blank}: the language in 12 steps
- [Writing Effects](https://github.com/arendst/Tasmota/blob/development/lib/libesp32/berry_anim_1d/docs/Writing_Effects.md){target=_blank}: how to design an effect, and what to do when it does not look right
- [Language Reference](https://github.com/arendst/Tasmota/blob/development/lib/libesp32/berry_anim_1d/docs/Dsl_Reference.md){target=_blank}: every statement, function and error message
- [Effects](https://github.com/arendst/Tasmota/tree/development/lib/libesp32/berry_anim_1d/anim_examples){target=_blank} and [tutorials](https://github.com/arendst/Tasmota/tree/development/lib/libesp32/berry_anim_1d/anim_tutorials){target=_blank}: working programs

!!! tip "Using an AI assistant"
    The language is designed to be written by AI agents as well as by people. Give your assistant the Language Reference and Writing Effects, then describe the effect you want.

## Coming from the Berry Animation Framework

Programs written for the deprecated framework do not run in Anim-1D and need to be rewritten. [Writing Effects, section 8](https://github.com/arendst/Tasmota/blob/development/lib/libesp32/berry_anim_1d/docs/Writing_Effects.md#8-coming-from-the-first-animation-dsl){target=_blank} translates its constructs. The two libraries use different names and compile options.
