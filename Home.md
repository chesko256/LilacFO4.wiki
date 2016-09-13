### Introduction

**Lilac** is a behavior-driven development framework for Papyrus. It has a clean, [Jasmine](http://jasmine.github.io)-like syntax so you can quickly write tests for your mods.

All of Lilac is contained in a single script file, **Lilac.psc**. There is no complex set-up or installation.

Lilac does not require any external dependencies.

It is currently available for Fallout 4 and [Skyrim](https://github.com/chesko256/Lilac).

### Differences between Skyrim and Fallout 4

The primary difference between Lilac for Skyrim and Lilac for Fallout 4 is that the `expect()` function in Fallout 4 is dynamically typed.

Instead of this:

    ; Lilac for Skyrim
    expectInt(x, to, beEqualTo, 5)
    expectForm(myCoolSword, to, beEqualTo, SwordProperty)
    expectFloat(y, to, beGreaterThan, 7.0)
    expectBool(is_enabled, to, beTruthy)
    expectString(person_name, to, beEqualTo, "Bob")

You can do this:

    ; Lilac for Fallout 4
    expect(x, to, beEqualTo, 5)
    expect(myCoolSword, to, beEqualTo, SwordProperty)
    expect(y, to, beGreaterThan, 7.0)
    expect(is_enabled, to, beTruthy)
    expect(person_name, to, beEqualTo, "Bob")