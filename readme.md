# Keyboard project

P.S. This is discontinued as the program I made this for had a really strict budget and this blows over it due to the irregularity of my layout that I can't order pre made kits, which are much cheaper than finding 84 1u, 3 2u, and 2 3u seperately.

## What I have learned:

* I improved my skills with designing PCBs 
* I learned how to use Onshape, especially how to split a part into two
* I learned how keyboards are designed in general
* Learned how to use RMK to easily configure layouts

## Why I decided to make this project?

There was a couple reasons why, first, I want a keyboard that I would like using, second, I wanted to get more experience with just designing things in general, and third, one of my friends make one and I wanted to experience it myself beyond the words of my friend.

## Specs:

* 89 key keyboard
* Mostly ortholinear
* 8 free to program keys via Vial
* Open air design for the Raspberry Pi Pico
* Diode matrix design
* Sandwich case design

# Firmware

[Commits found here](https://github.com/UserName155a/RMK-template-clone)

### How to flash:

Plug board into computer and hold boot button.

A USB device should appear in files manager.

Copy the UF2 file into it.

[More information here](https://rmk.rs/docs/user_guide/flash_firmware)

# PCB design options on JLCPCB:

* 1.6mm thickness
* Green PCB color
* 2 layer
* LeadFree HASL
* Untented via plating

Calculated price: $26.60

BOM

| Quantity      | Name          | Price         | Source        |
| ------------- | ------------- | ------------- | ------------- |
| 1             | PCB           | $26.60        | [JLCPCB](https://jlcpcb.com)        |
| 100           | Diodes        | $3.65         | [Digikey](https://www.digikey.com/short/z8jz1nzh) |
| ------------- | ------------- | ------------- | ------------- |


Image of schematics
<img width="1125" height="772" alt="image" src="https://github.com/user-attachments/assets/93bf4714-51c0-427e-9122-6ff91002d482" alt="Image of schematics">

Image of PCB
<img width="1556" height="695" alt="image" src="https://github.com/user-attachments/assets/3e2c5b57-6146-44f5-913c-ea28185dc606" alt="Image of PCB">

Image of my case
<img src="src/images/KeyboardCase.png" alt="Image of my case">

Image of PCB (again)
<img width="1740" height="898" alt="image" src="https://github.com/user-attachments/assets/097bbf6e-ebac-4635-bea6-a146feb038b8" alt="PCB part 1 -- front">
<img width="926" height="899" alt="image" src="https://github.com/user-attachments/assets/610dd5fc-5536-40bd-b4e6-fff08a37c912" alt="PCB part 2 -- front">
<img width="1421" height="875" alt="image" src="https://github.com/user-attachments/assets/705ac2ff-d5f7-461d-a079-5c4c4542b0a9" alt="PCB part 1 -- back">
<img width="1210" height="899" alt="image" src="https://github.com/user-attachments/assets/82ad2b06-d76a-4d1e-971c-4bf3b077b5ae" alt="PCB part 2 -- back">



