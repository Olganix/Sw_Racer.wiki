Each model can have multiple Anims, even with the same flags, so either these are different animations OR each model has multiple bones - which one it is, is currently unknown.
The game must also somehow keep track when the next animation or bone starts.

# Anim

```xml
<Anim>

  <!-- Assert that this is 0 and don't export it -->
  <unk0 i_0="0x0" i_1="0x0" i_2="0x0" i_3="0x0" i_4="0x0" i_5="0x0" i_6="0x0" i_7="0x0" i_8="0x0" i_9="0x0" i_10="0x0" i_11="0x0" i_12="0x0" i_13="0x0" i_14="0x0" i_15="0x0" i_16="0x0" i_17="0x0" i_18="0x0" i_19="0x0" i_20="0x0" i_21="0x0" i_22="0x0" i_23="0x0" i_24="0x0" i_25="0x0" i_26="0x0" i_27="0x0" i_28="0x0" i_29="0x0" i_30="0x0" i_31="0x0" i_32="0x0" i_33="0x0" i_34="0x0" i_35="0x0" i_36="0x0" i_37="0x0" i_38="0x0" i_39="0x0" i_40="0x0" i_41="0x0" i_42="0x0" i_43="0x0" i_44="0x0" i_45="0x0" i_46="0x0" i_47="0x0" i_48="0x0" i_49="0x0" i_50="0x0" i_51="0x0" i_52="0x0" i_53="0x0" i_54="0x0" i_55="0x0" i_56="0x0" i_57="0x0" i_58="0x0" i_59="0x0" i_60="0x0" />

  <!-- Something to do with playback length; NOT a vector -->
  <unk1_X float="10.0" />
  <unk1_Y float="10.0" />
  <unk1_Z float="10.0" />

  <!-- Always 0x11, 0x0, 0x0 ? -->
  <unk2 u8="0x11" />
  <unk3 u8="0x0" />
  <unk4 u8="0x0" />

  <!-- Split into 2x u4 ? -->
  <!--
    Higher 4 bit: always 3 ?
    Lower 4 bit:
       0 = ???: *None*
       1 = ???: a
       2 = ???: *None*
       3 = ???: *None*
       4 = ???: a, b
       5 = ???: *None*
       6 = ???: a,b,c,d
       7 = ???: a,b,c
       8 = Rotation? [0x38]: x,y,z,angle
       9 = Position? [0x39]: x,y,z
      10 = ???: a,b,c
      11 = ???: a
      12 = ???: a
      13 = ???: *None*
      14 = ???: *None*
      15 = ???: *None*
  -->
  <flags u8="0x39" />

  <!-- Something to do with playback length; NOT a vector -->
  <unk5_X float="10.0" />
  <unk5_Y float="10.0" />
  <unk5_Z float="1.0" /> <!-- Maybe playback rate / speed? -->

  <!-- Always 0x0, 0x0, 0x1 ? -->
  <unk6 u32="0x0" />
  <unk7 u32="0x0" />
  <unk8 u32="0x1" />

  <nbKeyFrames u32="2" />
  <ListKeyframes nbComponents="3"> <!-- Number of components should be implied anyway, no need to turn this into a field -->
    <Keyframe time="0.0" x="7752.05176" y="4886.7002" z="-23.1255531" />
    <Keyframe time="10.0" x="7628.12207" y="4864.42627" z="-23.1255531" />
  </ListKeyframes>
</Anim>
```

# Section52

```xml
<Section52>

  <unk0 u16="0x5" />  <!-- Probably signed int16 -->
  <unk2 u16="0xffbd" /> <!-- Probably signed int16 -->
  <unk4 u16="0x16" /> <!-- Probably signed int16 -->

  <unk6 u16="0x0" /> <!-- Always 0? padding? -->

  <unk8 u8="0xff" />
  <unk9 u8="0x5f" />
  <unk10 u8="0xf" />
  <unk11 u8="0x21" />
  <unk12 u8="0x98" />
  <unk13 u8="0xf6" />
  <unk14 u8="0x46" />
  <unk15 u8="0xff" />
</Section52>
```