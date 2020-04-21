# Initial work breakdown 
**subject to change and review**

_in no specific order_

- [ ] Review Labview Implementation.
  - [x] Do block diagram of gross level design.
  - [ ] extract transfer functions from the implementation.
- [x] Spell out control requirements.
  - [x] control hardware. (Raspbery Pi)
  - [x] display.  (Raspberry Pi LCD display)
  - [x] user input. (single rotary dial with push button)
- [x] select Target OS (raspberian, or some other linux).
    * raspbain desktop (minimal install for dev) https://github.com/JamVent/wiki/issues/5
- [x] Select software dev language.
  - [x] C, C++, Python?  ( selected C++)
  - [x] Select Which flavor of the language (python 3.7 and friends, or c++14, c++17, etc) some of this may be driven by the gui framework
- [x] Select software dev tools.
  - [x] preliminary selection VisualGDB, need license $$ ($160 a seat)
- [x] Select Gui Framework to use
  - [x] proof of concept demonstrating Gui with language and dev tools.  (QT)
  - [x] what choice of language standard will this dictate (C++)
- [x] Setup Software dev environment for multiple team members to use.
  - [x] decide on what OS's supported. 
     * VisualGDB (Windows only), 
     * NOTE: may have to revisit, need license $$ ($160 a seat).
  - [x] examine the possibility of using containers or vm's to standardize the dev (Vagrant).
     * cygwin and vagrant + QT was a unending series of errors to fix...
     * Not using this tech...
- [x] Decide if we want to have a Software Model of the hardware for SW dev?..
     * yes we do, this will expedite the testing.
- [ ] Design software Architecture (the simpler the better).\
  - [x] top level block diagram design done.
  - [ ] design inter block api's.
- [ ] software test and validation plan.
  - [ ] define approach and requirements.
- [ ] Custom hardware design needed for this project.
  - [ ] hw design.
  - [ ] plan for prototype quantities.
  - [ ] fabrication plan.



