# Mixer Configuration

## Live Goal

The iLive mix engine is configurable, so the Companion module should eventually
discover these counts from AHNet instead of relying on manual config fields:

```text
Mono Groups
Stereo Groups
Mono FX Sends
Stereo FX Sends
Mono Auxes
Stereo Auxes
Main mode
Mono Matrices
Stereo Matrices
Monitor wedge/IEM layout
Input stereo status
```

## AHNet Object Candidate

The extracted native simulator contains:

```text
MixerConfigurationSettings
../iDR-LiveStageBoxSim/MixerConfigurationSettings.cpp
```

This is the strongest root lookup candidate for live mixer config.

The Java class `cMixConfigurationSettings` defines `MIX_CONFIGURATION_SETTINGS_SIZE = 13`.
Those 13 stored fields are:

```text
MonoGroups
StereoGroups
MonoFXs
StereoFXs
MonoAuxs
StereoAuxs
Mains
StereoMatrices
MonoMatrices
LongMonoWedge
LongStereoWedge
LongMonoIEM
LongStereoIEM
```

This exactly matches the factory show XML shape, so the live object likely
contains these same values in AHNet parameter form.

Related class/string clues:

```text
cChannelMapperDiscovery
cChannelMapperDiscoveryManager
cAudioSourceDetailsManager$cMixConfigChangeListener
cDefaultChannelStripTypeRangeDocumentContCDrv$cMixerConfigChangedListener
cMonoChannelStripTypeRangeDocumentContCDrv$cMixerConfigChangedListener
```

Error/status strings from the simulator:

```text
Unknown Main Mix Mode
Unknown Mix Type
Not a valid mixer configuration
Asked for a bus for an invalid channel strip type
Checking Mix exists for unhandled type %d
Mix Channel Type %d Number %d does not exist
```

## Mix Type Strings

The simulator contains these mix type labels:

```text
Mono Group
Stereo Group
Mono FX
Stereo FX
Mono Aux
Stereo Aux
Main
Mono Matrix
Stereo Matrix
Mono Wedge
Stereo Wedge
Mono IEM
Stereo IEM
Wedge
```

The extracted `eChannelStripType` enum gives maximum configured counts:

```text
INPUT_CHANNEL          max 141
MONO_GROUP_CHANNEL     max 30
STEREO_GROUP_CHANNEL   max 15
MONO_AUX_CHANNEL       max 30
STEREO_AUX_CHANNEL     max 15
MONO_FX_CHANNEL        max 8
STEREO_FX_CHANNEL      max 8
MAIN_CHANNEL           max 4
MONO_MATRIX_CHANNEL    max 32
STEREO_MATRIX_CHANNEL  max 16
FX_RETURN_CHANNEL      max 8
OUTPUT_CHANNEL         max 32
DCA_CHANNEL            max 16
MONO_WEDGE_CHANNEL     max 1
STEREO_WEDGE_CHANNEL   max 1
MONO_IEM_CHANNEL       max 1
STEREO_IEM_CHANNEL     max 1
```

The extracted main mix mode enum names and labels are:

```text
MAIN_MIX_MODE_MONO       Mono
MAIN_MIX_MODE_LR         Left / Right
MAIN_MIX_MODE_LR_SUB     L R Sub
MAIN_MIX_MODE_LRM        L R M
MAIN_MIX_MODE_LCR        L C R
MAIN_MIX_MODE_LCR_SUB    L C R Sub
MAIN_MIX_MODE_LCRM       L C R M
MAIN_MIX_MODE_LCR_PLUS   L C R plus
MAIN_MIX_TYPE_NONE       None
MAIN_MIX_MODE_RADIO_LRM  Radio L R M
```

The extracted main channel enum names are:

```text
MAIN_MIX_LEFT
MAIN_MIX_RIGHT
MAIN_MIX_CENTRE
MAIN_MIX_MONO
MAIN_MIX_SUB
MAIN_MIX_FILL
MAIN_MIX_INVALID
```

Each configured bus is represented internally as `cMixesChannelData`:

```text
mChannelStripType
mChannelStripTypeNumber
mMixOutputNumber
mBusNumber
mStereo
mChannelSubType
```

Channel subtypes are:

```text
MONO
STEREO_LEFT
STEREO_RIGHT
```

Useful methods found in the class:

```text
GetBusNumberForMixStripByType(channelStripType, numberInType)
GetOutputNumberForMixStripByType(channelStripType, numberInType)
GetChannelStripTypeFromMixOutputNumber(mixOutput)
GetChannelStripTypeNumberFromMixOutputNumber(mixOutput)
GetChannelStripTypeFromBusNumber(bus)
GetChannelStripTypeNumberFromBusNumber(bus)
GetMixTypeFromMixOutputNumber(mixOutput)
IsMixOutputChannelStereo(mixOutput)
GetNumberOfActualMixOutputChannels()
DoesMixChannelExist(channelStripType, numberInType)
```

This means once the 13 config fields are decoded, bus/output numbering can be
computed locally using the same model as iLive Editor.

## Factory Show XML Fields

iLive Editor factory show files expose the mixer config as XML fields. These are
useful as a reference shape for the AHNet config object:

```text
MonoGroups
StereoGroups
MonoFXs
StereoFXs
MonoAuxs
StereoAuxs
Mains
StereoMatrices
MonoMatrices
LongMonoWedge
LongStereoWedge
LongMonoIEM
LongStereoIEM
InputStereoStatus
```

Observed factory show configs:

```text
1_FOH-LRSub.xml
  MonoGroups=4 StereoGroups=2 MonoFXs=6 StereoFXs=0
  MonoAuxs=8 StereoAuxs=2 Mains=LRS
  StereoMatrices=2 MonoMatrices=4

2_FOH-LR.xml
  MonoGroups=4 StereoGroups=2 MonoFXs=6 StereoFXs=0
  MonoAuxs=8 StereoAuxs=2 Mains=LR
  StereoMatrices=2 MonoMatrices=4

3_FOH-LCR.xml
  MonoGroups=4 StereoGroups=2 MonoFXs=6 StereoFXs=0
  MonoAuxs=8 StereoAuxs=2 Mains=LRC
  StereoMatrices=2 MonoMatrices=4

4_MON-8m6st.xml
  MonoGroups=2 StereoGroups=1 MonoFXs=6 StereoFXs=0
  MonoAuxs=8 StereoAuxs=6 Mains=None
  StereoMatrices=1 MonoMatrices=2
  LongMonoWedge=true LongStereoIEM=true

5_Split-FOH-slave.xml
  MonoGroups=4 StereoGroups=2 MonoFXs=6 StereoFXs=0
  MonoAuxs=8 StereoAuxs=2 Mains=LRS
  StereoMatrices=2 MonoMatrices=4

6_Split-MON-slave.xml
  MonoGroups=2 StereoGroups=1 MonoFXs=6 StereoFXs=0
  MonoAuxs=8 StereoAuxs=6 Mains=None
  StereoMatrices=1 MonoMatrices=2
  LongMonoWedge=true LongStereoIEM=true

7_DualRack-FOH.xml
  MonoGroups=4 StereoGroups=2 MonoFXs=6 StereoFXs=0
  MonoAuxs=8 StereoAuxs=2 Mains=LRS
  StereoMatrices=2 MonoMatrices=4
```

`InputStereoStatus` appears as a comma-separated boolean list for input channels.

## Current Live Test Configuration

The user-reported live configuration during reverse engineering was:

```text
Group: 0 mono / 7 stereo
FX: 4 mono / 0 stereo
Aux: 6 mono / 2 stereo
Matrix: 0 mono / 3 stereo
Main: LR
```

This is a useful target when testing `MixerConfigurationSettings`.
