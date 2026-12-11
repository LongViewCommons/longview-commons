# Energy: Use Less, Depend Less, and Measure What You Can

*Part of the [Longview Commons](README.md) — practical independence for ordinary households.*

Energy is the dependency most households never look at. The lights work, the
heat comes on, the bill arrives — and almost nobody sees the system behind it or
the choices inside their own home that drive it. That invisibility is exactly
what makes it fragile and expensive.

This guide is the household energy layer of practical independence: how to
understand what your home actually uses, how to cut the waste that costs you
money every month, how to measure your home's energy with open tools, and an
honest look at small-scale generation. It is the third foundational household
guide, after [water](WATER.md) and [repair](REPAIR.md).

> **The one idea to keep:** the cheapest energy is the energy you don't use.
> A monitor reveals where it goes; **you** decide what to do about it. Measuring
> alone saves nothing — action does.

**A note on what this guide is.** This is the commons' first concrete
*absorb-and-improve* effort. The open world already has an excellent layer for
*measuring* home energy: **OpenEnergyMonitor (OEM)**, whose hardware designs are
licensed **CC BY-SA** — the same open license family as this project. We don't
rebuild what OEM has already built well. Instead this guide adds the layer OEM
doesn't provide: the plain-language, household-level bridge from *"here is a
precise monitor"* to *"here is how your family uses less, spends less, and
depends less."* We link to and credit OEM's open work throughout, as their
license asks.

---

## 1. Understand what your home actually uses

You can't manage what you don't understand, so start with the units and the bill.

- **Energy is measured in kilowatt-hours (kWh).** One kWh is one kilowatt of
  power used for one hour — roughly running ten LED light bulbs for eight hours,
  or a space heater for one hour. Your meter counts kWh; your bill charges for them.
- **Power (kW) vs. energy (kWh).** Power is how *hard* something works at a
  moment; energy is power multiplied by *time*. A 1,500 W space heater running
  five hours uses 7.5 kWh. Small loads running a long time can matter as much as
  big loads running briefly.
- **Read your bill like a map.** Most bills break into: a charge for the energy
  (kWh) you used, plus **delivery/grid charges** for the wires and poles that
  bring it to you, plus sometimes taxes and fees. The energy charge is the part
  you can directly influence by using less; the delivery part you influence by
  using less *peak* power in some rate plans. Bill structures vary by state and
  utility, so read your own — a public-utility consumer page for your state is a
  good starting point.
- **Find your baseline.** Look at 12 months of bills (or your utility's online
  usage history) to see your normal range and which months spike. Heating and
  cooling months usually dominate; that tells you where the money goes.

*Sources: [Texas PUC — Understanding Your Bill](https://www.puc.texas.gov/consumer-help/electricity/understanding-bill/Default.aspx) (a government consumer page; bill formats differ by state) and the U.S. Department of Energy's [Energy Saver guide](https://www.energy.gov/sites/default/files/2022-08/energy-saver-guide-2022.pdf).*

---

## 2. Cut the waste that costs you every month

The U.S. Department of Energy's guidance and common sense point to the same
short list. Work roughly in this order — biggest, cheapest wins first:

- **Heat and cool the house, not yourself.** Heating and cooling is usually the
  largest share of a home's energy. The cheapest improvement is often **sealing
  air leaks and adding insulation** before buying any equipment. A drafty house
  pays twice — once to heat it and once to lose it.
- **Switch to LED lighting.** LEDs use a fraction of the electricity of old
  incandescent bulbs and last far longer. It is the rare upgrade that saves money
  and convenience at the same time.
- **Turn down the thermostat a few degrees** (and up in summer), within
  comfort. Small shifts across a season add up.
- **Kill standby power.** Electronics that glow, blink, or "keep time" draw
  power around the clock. Power strips on TVs, consoles, and desk gear let you
  switch a whole cluster off.
- **Use appliances efficiently.** Run the dishwasher and washing machine with
  full loads, use cold water wash when it cleans well, and air-dry laundry when
  you can. Older, inefficient appliances may be worth replacing with efficient
  ones — but do the math on what the new one will actually save you.
- **Fix the envelope.** Weather-stripping doors, caulking windows, and curtain
  choices are cheap and stack up. The DOE's [Home Energy Checklist](https://www.energy.gov/cmei/femp/home-energy-checklist)
  walks through a room-by-room pass.

The pattern: **reduce demand first, then consider supply.** Every kWh you don't
use is a kWh you don't have to generate, transmit, or pay for — and it's the one
no utility can raise the price on.

*Source: [U.S. Department of Energy — Energy Saver guide](https://www.energy.gov/sites/default/files/2022-08/energy-saver-guide-2022.pdf) and [Home Energy Checklist](https://www.energy.gov/cmei/femp/home-energy-checklist).*

---

## 3. Measure your home's energy with open tools

Once you've cut the obvious waste, measurement tells you where the rest goes —
and keeps you honest about whether your changes worked.

**Why open matters here.** A home energy monitor is a device you own, running on
your hardware, reporting to software you can inspect. That is practical
independence in miniature: you see your own consumption, you are not renting
insight from a utility portal that can change or disappear.

**OpenEnergyMonitor (OEM)** is the strongest open effort in this space, and this
guide builds on it rather than reinventing it:

- **The emonPi** is an all-in-one monitor: clip-on **CT current sensors** clamp
  around a wire (non-invasive — no cutting into mains wiring) and a plug-in
  voltage adapter, and it logs your home's electricity use every few seconds to a
  local dashboard (EmonCMS) that you control.
- **It expands** with wireless sensor nodes for more circuits and temperature,
  and can even monitor heat pumps.
- **Its hardware designs are CC BY-SA** — you can study, build, modify, and share
  them, the same freedoms as this project. Its teaching site (learn.openenergymonitor.org)
  explains the theory if you want to go deeper.

**Start simple and safe.** The clip-on CT sensors are the safe part — they do not
require opening your panel or touching live conductors. If a monitor needs work
*inside* your electrical panel, or you are not confident, that part is a
licensed electrician's job (see the [repair guide](REPAIR.md), section 1). Many
households get enormous value from clamp-on monitoring alone; OEM also sells
prebuilt units and kits if you'd rather buy than build.

**What to do with the data.** Watch which circuits and hours drive your use, test
whether an efficiency change actually moved the number, and catch a failing
appliance or a silent leak before it becomes a bill or a breakdown. A monitor is
a mirror — it shows you the truth so you can act.

*Sources: [OpenEnergyMonitor](https://openenergymonitor.org/homepage/about) (hardware CC BY-SA 3.0; see also [learn.openenergymonitor.org](https://learn.openenergymonitor.org/)) and the [OEM system documentation](https://docs.openenergymonitor.org/overview.html).*

---

## 4. Small-scale generation — an honest look

Generating some of your own power is the strongest form of "depend less," but it
is the part of energy most prone to hype. Here is the honest version.

- **Solar panels** are the common choice. They work, they cut daytime grid draw,
  and in good sun with good rates they can pay back over time. But the payback
  depends on your sun, your rate, your roof, and your usage — **run the actual
  numbers for your home** before assuming any figure you read online.
- **Start by using less first.** It is almost always cheaper to remove a kilowatt
  of demand than to add a kilowatt of generation. Size any system against your
  *reduced* usage, not your old one.
- **Grid-tied systems need coordination.** Connecting generation to your home's
  wiring and the utility grid involves permits, an interconnection agreement with
  your utility, and code-compliant work. **Plan on a licensed electrician** for
  the connection, and check your local incentives (in the U.S., the DOE and your
  state energy office maintain lists of rebates and tax credits).
- **DC power is no joke.** Solar panels produce direct current that can arc and
  cause serious burns or fire; a system is live in daylight and cannot be simply
  "switched off" at the panel. This is not a place to improvise.
- **Other sources** (a small wind turbine, a micro-hydro stream, a generator) each
  fit specific situations. Be skeptical of any "off-grid for nothing" pitch; real
  independence usually means *hybrid* — grid connection as a backup, not an enemy.

The independence frame: generation is worth it when it lowers your dependence and
your cost *for your specific situation* — not because "solar good." Measure first,
reduce second, generate third, and do the electrical work safely.

*Sources: [U.S. Department of Energy — Energy Saver guide](https://www.energy.gov/sites/default/files/2022-08/energy-saver-guide-2022.pdf); for incentives and interconnection, consult your state energy office and utility. Electrical safety boundaries follow the [repair guide](REPAIR.md).*

---

## 5. Safety boundaries (non-negotiable)

Energy moves at mains voltage, and it does not warn you. The rules from the
[repair guide](REPAIR.md) apply in full here, with extra weight:

- **Clip-on CT sensors** that clamp around a cable are the safe, non-invasive
  way to monitor — use them.
- **Anything inside the panel, any new circuit, any generation wiring, or any
  work on live parts → a licensed electrician.** Not "if you're comfortable."
  Full stop.
- **Never assume a circuit is dead** until you've tested it. Treat every conductor
  as live.
- **Carbon monoxide:** if you burn fuel for heat or power (generator, furnace,
  water heater), install CO alarms and follow the [repair guide](REPAIR.md) —
  get out and call 911 if one sounds.

A saved dollar is never worth a shock, a fire, or a trip to the emergency room.

---

## 6. The independence picture

Step back and the pattern matches the rest of practical independence:

- **Use less** → a smaller bill and a smaller footprint on the grid, in money and
  in principle.
- **Measure with tools you own** → insight you keep, not a subscription you rent.
- **Generate a share yourself** → less dependence on a utility that can raise
  prices, change terms, or fail.
- **Do the electrical work safely, and call a pro when you should** → independence
  that lasts, because it doesn't end in an accident.

None of this requires abandoning the grid. It requires *not being at its mercy* —
knowing what you use, cutting what you can, measuring what you can't see, and
owning the knowledge either way.

---

## Sources

- U.S. Department of Energy — [Energy Saver guide (PDF)](https://www.energy.gov/sites/default/files/2022-08/energy-saver-guide-2022.pdf)
- U.S. Department of Energy — [Home Energy Checklist](https://www.energy.gov/cmei/femp/home-energy-checklist)
- Public Utility Commission of Texas — [Understanding Your Bill](https://www.puc.texas.gov/consumer-help/electricity/understanding-bill/Default.aspx) (example of a government consumer bill guide; formats vary by state)
- OpenEnergyMonitor — [about](https://openenergymonitor.org/homepage/about), [system documentation](https://docs.openenergymonitor.org/overview.html), and [learn site](https://learn.openenergymonitor.org/) (hardware licensed CC BY-SA 3.0)

This guide is the commons' first *absorb-and-improve* effort: it builds on
OpenEnergyMonitor's open (CC BY-SA) work and adds the household layer OEM does
not. The efficiency and bill guidance condenses public material from the DOE and
a state utility commission, written in plain language so you can check it,
correct it, and improve it.

---

*Put it into practice:* the [Household Independence Templates](TEMPLATES.md)
include an **energy audit & bill tracker** for this guide.

## Attribution and license

This guide is licensed under the
[Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA
4.0)](LICENSE.md) — the same license as the rest of Longview Commons.

It references and builds on the open work of **OpenEnergyMonitor**, whose
hardware designs are licensed **CC BY-SA 3.0** and whose teaching content is
licensed **CC BY-SA 4.0**. As those licenses require, we credit OEM and share any
adaptations under the same terms. We are grateful to OEM for building this layer
in the open; this guide stands on it.

You may share this guide and adapt it for any purpose, even commercially, as long
as you credit Longview Commons, credit OpenEnergyMonitor where their work is
referenced, link to the license, note your changes, and license what you make
under the same terms.

Found an error, a better method, or a local rate or incentive this guide misses?
Open an issue or pull request on the
[repository](https://github.com/LongViewCommons/longview-commons), or see
[CONTRIBUTING.md](CONTRIBUTING.md). Energy advice ages fast — rates, incentives,
and technology change — so keeping it current is part of the commons' work.