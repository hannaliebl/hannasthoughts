+++
date = "2026-12-14T07:15:00-04:00"
draft = false
title = "Making My Mini Splits Smart"
categories = ["House"]
tags = ["DIY", "Home Assistant", "Smart Home", "Tech", "Mini Splits"]
description="How I used a Serin Labs controller to make my Mitsubishi mini splits smart and connect them to Home Assistant."
summary = "How I used a Serin Labs controller to make my Mitsubishi mini splits smart and connect them to Home Assistant."
+++

I've been getting into smart home automations recently, specifically using [Home Assistant](https://www.home-assistant.io/). I've found the combination of a personal Claude Code license and Home Assistant to be an amazing combination for quickly building automations and knitting together disparate smart home ecosystems and devices.

We have mini splits on the second and third floors of our house. They all have their own remote which communicates via IR to each mini split head - one in the [attic](../finishing-the-attic) (MFZ-KJ09NA floor unit), and three on the second floor, in each of the bedrooms (MSZ-FS09NA wall units).

I was very interested in making these Mitsubishi mini splits smart so I could control them from my phone, see what temperature the unit itself is measuring at a given time, and connect them to Home Assistant for future, more sophisticated automations. The units I have don't have any built-in wifi or networking capabilities. Mitsubishi does sell their Kumo Cloud Wi-Fi adapter, and [buying it myself](https://hvacdirect.com/mitsubishi-kumo-cloud-wi-fi-adapter-pac-uswhs002-wf-2.html) would be about $190 for each head, so nearly $800 total for my four units. The open source community has [written firmware](https://github.com/MitsubishiCN105ESPHome/MitsubishiCN105ESPHome) for Mitsubishi heat pumps, though, and so I decided to do a little research to try to figure out a cheaper way to get the smart functionality I wanted without spending hundreds of dollars.

## Getting a Controller

Mitsubishi units have a service port on the indoor unit's circuit board called CN105, and so you can connect to that to control the unit. There are two really good blog posts on how to do this yourself: [here](https://jhthompson12.github.io/2025-01-27-MiniSplit-Controller) and [here](https://chrdavis.github.io/hacking-a-mitsubishi-heat-pump-Part-1/). Most DIY guides have you buy a small ESP32 Wi-Fi board and a CN105 connector cable, then crimp and solder them together. That's doable, perhaps, but I don't solder very often, and there's a company called [Serin Labs](https://serin-labs.github.io) that sells the [controller already assembled](https://serin-labs.com/controller.html): it's an [M5Stack NanoC6](https://docs.m5stack.com/en/core/NanoC6) board on a 20 cm CN105 cable that plugs straight into the unit. Their [website](https://serin-labs.github.io/setup) lets you check if your model works with their controller, and has detailed directions for installing firmware for whatever system you want to control your mini split with, including the open source [ESPHome](https://esphome.io/) firmware (built on [MitsubishiCN105ESPHome](https://github.com/echavet/MitsubishiCN105ESPHome)) that I used and that works with Home Assistant. I decided $35 was well worth the price for pre-built convenience and the assurances that their controller will work with my exact models.

I ordered a single controller to try it out on our bedroom unit (the MSZ-FS09NA; these steps are specific to that model), and it worked seamlessly. The most complicated and intimidating part was actually opening up the mini split head to get to the circuit board, so I thought I'd detail that, as well as any additional steps.

## Flashing the Firmware

The first part is flashing the firmware, which you do once, before the controller goes in the wall unit.

1. Plug the controller into your computer with a USB-C data cable.
2. Open Serin's [web flasher](https://serin-labs.github.io/esphome/setup) and pick ESPHome.
3. When it's done, it asks for your Wi-Fi network and connects.

## Installing It in the Mini Split

The most labor-intensive part of this all was actually getting access to the CN105 port. I referenced the [service manual](https://www.mylinkdrive.com/viewPdf?srcUrl=http://s3.amazonaws.com/enter.mehvac.com/DAMRoot/Original/10006\M_MSZ-FS06-18NA-U1_SERVICE_OBH872A.pdf) for my unit for help with this.

1. Turn off the breaker to the mini splits.
2. Verify the electricity is off. The remotes not working anymore is a good first sign. My Klein non-contact voltage tester was still lighting up red on the mini split, which was a little alarming, so I later checked with a multimeter, too (see step 7).
3. Take off the big plastic front cover. On mine, you lift it up, then up some more, and it sort of pops off its hinges. This is the same cover you lift to get to the filters. As my HVAC tech said about this cover, "it feels like you're going to break it, but just keep gently pulling."
4. Next, remove the three screws holding the right plastic side panel.

   <div class="text-center inline-image-container">
     <img src="./side-panel-three-screws.jpg" alt="The mini split with its front cover removed, showing the right plastic side panel and its three screws" class="img-responsive img-center"></img>
     <div class="caption-container">
       <div class="inline-image-caption">With the front cover off, the right side panel and the three screws you need to remove in order to take off the side panel, marked in orange.</div>
     </div>
   </div>

5. The side panel slides out and down, because on my unit it has to fit over the little sensor at the bottom. You don't need to take the vanes off for this.
6. With it off, remove the two screws holding the metal cover over the circuit board, and pull the cover toward you.

   <div class="text-center inline-image-container">
     <img src="./metal-cover-two-screws.jpg" alt="The mini split with its right side panel removed, showing the metal cover over the circuit board with its two screws circled" class="img-responsive img-center"></img>
     <div class="caption-container">
       <div class="inline-image-caption">With the side panel off, these two screws (marked in orange) need to come off next to remove the metal cover over the circuit board.</div>
     </div>
   </div>

7. I tested the voltage with a multimeter on the three wiring terminals under this cover for an extra sanity check before moving further.

   <div class="text-center inline-image-container">
     <img src="./multimeter-terminals.jpg" alt="Red and black multimeter probes touching two of the three wiring terminals inside the mini split" class="img-responsive img-center"></img>
     <div class="caption-container">
       <div class="inline-image-caption">Checking the three wiring terminals with a multimeter.</div>
     </div>
   </div>

8. With the board exposed, the CN105 port is easy to find. On my model it's the dark red one, with "CN105" printed above it.

   <div class="text-center inline-image-container">
     <img src="./circuit-board-cn105.jpg" alt="The mini split's circuit board with the metal cover removed, showing the dark red CN105 port near the bottom" class="img-responsive img-center"></img>
     <div class="caption-container">
       <div class="inline-image-caption">The exposed circuit board. CN105 circled in orange.</div>
     </div>
   </div>

9. The Serin cable only fits one way. I fed it through the existing cable guides. Make sure the Wi-Fi end of the controller ends up outside the metal electrical box, since it won't get a good wifi signal inside it. I chose to dangle mine down here:

   <div class="text-center inline-image-container">
     <img src="./serin-controller-installed-and-cable-routed.jpg" alt="The Serin controller cable routed through the cable guides next to the circuit board, with the controller hanging below" class="img-responsive img-center"></img>
     <div class="caption-container">
       <div class="inline-image-caption">The Serin cable plugged into CN105 and routed through the cable guides, with the controller dangling below the electrical box (circled in orange, again).</div>
     </div>
   </div>

10. Then put everything back together! Put the metal cover back on, fit the plastic side panel back over the sensor. That took me a few tries, but once it's seated properly it clicks into place. After all the screws are back in, reattach the top cover: both arms at once, drop each one into its little gray fork at the top, then press the bottom edge until it latches.

From there, I turned the unit on with the remote, waited a bit, and added the controller in Home Assistant. It immediately reported the unit's internal temperature reading, the set point, the mode, the fan speed, and even the direction of the vanes that aim the air.

A couple of things I noticed once it was running:

- The remote and Home Assistant both work, and Home Assistant sees remote changes right away. The one quirk is that the remote sends its entire state (mode, temperature, fan) every time you press a button, so pressing anything on the remote overrides whatever Home Assistant last set.
- The remote also does not show the status of what I set from the controller. This is fine since it's mostly just me using this unit, but it might be confusing for guests to see the remote set to a temperature that may not actually be what the unit is using if the set point came from the controller instead of the remote.
- Mitsubishi works in half-degree Celsius steps under the hood, so set points show up in Home Assistant as slightly odd Fahrenheit numbers: 66 on the remote is 66.2 °F, and 67 on the remote is 68 °F.
- Our bedroom is not close to a Wi-Fi access point, so the signal is weak (around −83 dBm). In the first night it dropped off Wi-Fi once, for 23 seconds, and reconnected on its own. The unit kept heating the whole time, since the controller is basically just a remote. It might be worth moving the controller around a bit to see if there's a better position for wifi access, but it's been fine for now.

## Automations

Once the controller was set up with Home Assistant, I could build some basic automations. In the winter, all I really do is keep it two degrees lower for most of the day (66 °F), bump it up to 68 °F at 6:30 pm, before we go to bed or hang out in our room and watch TV, and then drop it back down at 9 pm. Mini splits are inverter heat pumps, which run most efficiently when they hold a steady temperature, so [small setbacks like this are generally better than big ones](https://basc.pnnl.gov/library/avoid-deep-thermostat-setbacks-variable-capacity-heat-pumps).

Claude Code built this as a small set of helpers in Home Assistant, so I can change the times and temperatures from my dashboard without touching the automation. There's also a little status tile that says whether the unit is "On schedule," or "Overridden" if someone changed the temperature from what was programmed. It only touches the unit when it's in heat mode, so turning it off or switching it to another mode with the remote isn't undone by a schedule.

Here's the whole thing. The four helpers live in a package file:

```yaml
# packages/bedroom_mini_split.yaml
input_datetime:
  bedroom_mini_split_warm_time:
    name: Bedroom mini split warm-up time
    has_date: false
    has_time: true
  bedroom_mini_split_setback_time:
    name: Bedroom mini split setback time
    has_date: false
    has_time: true

input_number:
  bedroom_mini_split_warm_temp:
    name: Bedroom mini split warm temp
    min: 60
    max: 75
    step: 1
    unit_of_measurement: °F
    mode: box
  bedroom_mini_split_setback_temp:
    name: Bedroom mini split setback temp
    min: 60
    max: 75
    step: 1
    unit_of_measurement: °F
    mode: box
```

A small Jinja macro works out which temperature applies right now, so the automation and the status tile agree:

```jinja
{# custom_templates/mini_split.jinja #}
{% macro bedroom_schedule_target() -%}
{%- set start = states('input_datetime.bedroom_mini_split_warm_time')[:5] -%}
{%- set end = states('input_datetime.bedroom_mini_split_setback_time')[:5] -%}
{%- set hm = now().strftime('%H:%M') -%}
{%- set warm = (start <= hm < end) if start < end else (hm >= start or hm < end) -%}
{{- states('input_number.bedroom_mini_split_warm_temp' if warm else 'input_number.bedroom_mini_split_setback_temp') | float(0) | round(0) | int -}}
{%- endmacro %}
```

And the automation runs at both times, plus whenever I change a helper on the dashboard:

```yaml
# automations.yaml
- id: bedroom_mini_split_schedule
  alias: Bedroom mini split → evening warm-up and setback
  triggers:
    - trigger: time
      at: input_datetime.bedroom_mini_split_warm_time
    - trigger: time
      at: input_datetime.bedroom_mini_split_setback_time
    - trigger: state
      entity_id:
        - input_datetime.bedroom_mini_split_warm_time
        - input_datetime.bedroom_mini_split_setback_time
        - input_number.bedroom_mini_split_warm_temp
        - input_number.bedroom_mini_split_setback_temp
      not_to:
        - unknown
        - unavailable
  conditions:
    - condition: state
      entity_id: climate.bedroom_mini_split
      state: heat
  actions:
    - action: climate.set_temperature
      target:
        entity_id: climate.bedroom_mini_split
      data:
        temperature: >-
          {% from 'mini_split.jinja' import bedroom_schedule_target %}
          {{ bedroom_schedule_target() }}
  mode: queued
```

And here is how the dashboard card looks:

<div class="text-center inline-image-container">
  <img src="./dashboard-card.png" alt="Home Assistant dashboard card for the bedroom mini split, showing a 66 °F thermostat dial, mode buttons, and the schedule's warm-up and setback times and temperatures" class="img-responsive img-center"></img>
  <div class="caption-container">
    <div class="inline-image-caption">The bedroom mini split card on my Home Assistant dashboard.</div>
  </div>
</div>

## What's Next

I have plans to tackle a longstanding issue with humidity. I suspect my mini splits are oversized for summer cooling, so they reach their set point quickly without effectively removing moisture from the air. I hope some combination of independently measuring humidity with a small [SONOFF SNZB-02D](https://sonoff.tech/product/gateway-and-sensors/snzb-2d/) temperature and humidity sensor and toggling dry mode on the mini split on and off automatically based on that reading will make this problem a bit better than it is now.

But for now, it's nice to compare what the mini split thinks the temperature is with an actual temperature from the room, and to set the one small heating automation to make the bedroom a bit warmer when we are often in it and awake.
