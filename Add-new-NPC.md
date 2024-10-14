# Adding a New NPC Named "Proto" to Mason's Lab

### Step-by-Step Guide

#### 1. Define the NPC's Data

Add the new NPC's data, including its sprite, animation, script, and name.

#### [src/data/npcs.asm](src/data/npcs.asm)
```assembly
; Add the new NPC header to the NPCHeaderPointers table
NPCHeaderPointers:
	table_width 2, NPCHeaderPointers
	dw DrMasonNPCHeader
	; ... other NPC headers ...
	dw ProtoNPCHeader  ; Add the new NPC header here

; Define the new NPC's data
ProtoNPCHeader:
	db NPC_PROTO
	db SPRITE_OW_TECH
	db SPRITE_ANIM_LIGHT_NPC_UP
	db SPRITE_ANIM_BLUE_NPC_UP
	db $00
	dw Script_Proto
	tx ProtoNPCName
	db $00
	db $00
	db $00
	db $00
```

#### 2. Add the NPC to the Map

Specify the NPC's position, direction, and preload parameter.

#### [src/data/npc_map_data.asm](src/data/npc_map_data.asm)
```assembly
; Add the NPC to the Mason's Lab map
MasonLabNPCS:
	db NPC_DRMASON, $0e, $06, SOUTH
	dw Preload_DrMason
	; ... other NPCs ...
	db NPC_PROTO, $0A, $02, SOUTH  ; Add the new NPC with position (10, 2) and direction
	dw NULL  ; No preload needed for testing NPC
	db $00
```

#### 3. Define the NPC's Script

Create a script for the NPC to execute when interacted with.

#### [src/scripts/mason_laboratory.asm](src/scripts/mason_laboratory.asm)
```assembly
; Define the script for the testing NPC
Script_Proto:
	start_script
	print_npc_text ProtoNPCText1
	quit_script_fully
```

#### 4. Add Text Offsets

Add entries for the new NPC's text and name.

#### [src/text/text_offsets.asm](src/text/text_offsets.asm)
```assembly
	textpointer ProtoNPCText1                                     ; Add the new text pointer here
	textpointer ProtoNPCName                                     ; Add the new name pointer here
```

#### 5. Define the Text Entries

Add the actual text and name that will be displayed by the NPC.

#### [src/text/text14.asm](src/text/text14.asm)
```assembly
ProtoNPCText1:
	text "Hello. My name is Proto."
	line "I'm Jensybio's NPC"
	line "assistant in the game."
	line "They use me to test a"
	line "variety of features."
	done

ProtoNPCName:
	text "Proto"
	done
```

#### 6. Add NPC Constant

Add the new NPC constant.

#### [src/data/constants/npc_constants.asm](src/data/constants/npc_constants.asm)
```assembly
const NPC_DRMASON
const NPC_SAM
const NPC_TECH1
const NPC_TECH2
const NPC_TECH3
const NPC_TECH4
const NPC_TECH5
; ... other NPC constants ...
const NPC_PROTO  ; Add the new NPC constant here
```

#### 7. Add NPC Constant to Python Script

Add the new NPC constant to the Python script.

#### [tools/constants.py](tools/constants.py)
```python
NPC_CONSTANTS = [
    "NPC_DRMASON",
    "NPC_SAM",
    "NPC_TECH1",
    "NPC_TECH2",
    "NPC_TECH3",
    "NPC_TECH4",
    "NPC_TECH5",
    # ... other NPC constants ...
    "NPC_PROTO",  # Add the new NPC constant here
]
```

### Summary

1. **Define NPC Data**: Add the NPC's data in [npcs.asm](src/data/npcs.asm).
2. **Add NPC to Map**: Place the NPC on the map with position (10, 2) in [npc_map_data.asm](src/data/npc_map_data.asm).
3. **Define NPC Script**: Create a script for the NPC in [mason_laboratory.asm](src/scripts/mason_laboratory.asm).
4. **Add Text Offsets**: Add text pointers in [text_offsets.asm](src/text/text_offsets.asm).
5. **Define Text Entries**: Add the text and name in [text14.asm](src/text/text14.asm).
6. **Add NPC Constant**: Add the NPC constant in [npc_constants.asm](src/data/npc_constants.asm).
7. **Add NPC Constant to Python Script**: Add the NPC constant in [constants.py](src/constants.py).

By following these steps, you can successfully add a new NPC named "Proto" to Mason's Lab at coordinates (10, 2) that displays a single text message when interacted with.