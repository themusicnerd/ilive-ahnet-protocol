# iLive Editor Extracted Artifacts

These notes come from files extracted from iLive Editor 1.95:

```text
iLiveEditor/Contents/Java/iLive_Editor.jar
iLiveEditor/Contents/Java/idr-livesim.dylib
iLiveEditor/Contents/Java/shows/factory/*.xml
```

They are not official Allen & Heath documentation. Treat object names and class
names as strong probe targets, and treat numeric message layouts as unconfirmed
unless also verified by a live capture.

## Java AHNet Classes

`iLive_Editor.jar` contains a Java AHNet implementation under:

```text
com/allenheath/ahnet/
```

Classes of interest:

```text
cAHNet
cAHNetDeviceDefines
cAHNetMessage
cAHNetMessPool
cAHNetMessagePool
cAHNetNetObjectNames
cAHNetcfg
cAudioNet
cClientConnectionThread
cClientThread
cConnectionThread
cConnectionThreadBase
cDatagramThread
cNetConnt
cNetObject
cObjectHandleCache
cParameterLinkingCommand
cRegistryRouter
cServerThread
cSyscall
cSystemBuilder
cUDPConnectionThread
cUDPServerThread
```

Useful method/constant names from these classes:

```text
AHNET_PORT_NUMBER
AHNET_DISCOVERYPORT
AHNET_UDP_PORT_NUMBER
NETWORK_REG_FIND_OBJECT_METHOD
NetworkCreateUDPConnectionThread
NetworkRegFindObject
SendNetworkMessage
SendNetworkDatagramMessage
FindObject
GetObjectName
GetAllObjects
GetTotalObjectsAndLinks
GetNumberOfNetworkObjects
```

Common AHNet method names visible in `cMethods`:

```text
M_INVALID_MESSAGE
M_REG_TICK
M_REPLY_OK
M_REPLY_FAIL
M_REG_FIND_OBJECT
M_TEST_PRINT_REGISTRY
M_OBJECT_ADD_TO_INFORM_LIST
M_OBJECT_REMOVE_FROM_INFORM_LIST
M_OBJECT_ADD_TO_DELETE_LIST
M_OBJECT_REMOVE_FROM_DELETE_LIST
M_OBJECT_DELETED
M_ALL_SET_CURRENT_STORE
M_ALL_GET_CURRENT_STORE
M_ALL_COPY_DEFAULT_TO_CURRENT_STORE
M_ALL_SET_CURRENT_STORE_IF_NOT_SAFED
M_ALL_UPDATE_CURRENT_STORE
```

## Native Simulator Source Paths

`idr-livesim.dylib` contains source-path strings from the native simulator.
These are useful because they name the original C++ implementation units:

```text
../AHNet/ConnectionThreadBase.cpp
../AHNet/ContCtrl.cpp
../AHNet/NetObjct.cpp
../AHNet/Posix/ClntConn.cpp
../AHNet/Posix/LostComms.cpp
../AHNet/Posix/NetConnt.cpp
../AHNet/Posix/UDPConnectionThread.cpp
../AHNet/Posix/UDPServerThread.cpp
../AHNet/Posix/UnitFinder.cpp
../AHNet/Posix/clntthrd.cpp
../AHNet/Posix/connthrd.cpp
../AHNet/Posix/servthrd.cpp
../AHNet/RegRoutr.cpp
../AHNet/SysBuild.cpp
../AHNet/audiodrv.cpp
../AHNet/messpool.cpp
../AHNet/switch.cpp
```

iLive simulator units relevant to metering, names, config, routing, and patching:

```text
../iDR-LiveStageBoxSim/DCALevelsAndMutes.cpp
../iDR-LiveStageBoxSim/FXManager.cpp
../iDR-LiveStageBoxSim/FXSendMixer.cpp
../iDR-LiveStageBoxSim/LimiterDesser.cpp
../iDR-LiveStageBoxSim/MainPAFLGains.cpp
../iDR-LiveStageBoxSim/MixerConfigurationSettings.cpp
../iDR-LiveStageBoxSim/MonitorManagerDrv.cpp
../iDR-LiveStageBoxSim/PatchManager.cpp
../iDR-LiveStageBoxSim/PatchNameDescriptionManager.cpp
../iDR-LiveStageBoxSim/PreAmpOptionManager.cpp
../iDR-LiveStageBoxSim/delay.cpp
../iDR-LiveStageBoxSim/gate.cpp
../iDR-LiveStageBoxSim/iDRLiveMeteringDriver.cpp
../iDR-LiveStageBoxSim/iDRLivePatchManager.cpp
../iDR-LiveStageBoxSim/iDRLiveSlavePatchManager.cpp
../iDR-LiveSurfaceSim/StripAuxChannel.cpp
../iDR-LiveSurfaceSim/StripDCAChannel.cpp
../iDR-LiveSurfaceSim/StripFXReturnChannel.cpp
../iDR-LiveSurfaceSim/StripGroupChannel.cpp
../iDR-LiveSurfaceSim/StripMainChannel.cpp
../iDR-LiveSurfaceSim/StripMatrixChannel.cpp
../iDR-LiveSurfaceSim/StripMonitorChannel.cpp
```

## AHNet Object Names Seen In The Simulator

These strings are high-value root lookup candidates.

Name/colour managers:

```text
Input Channel Name Colour Manager
Mono Group Channel Name Colour Manager
Stereo Group Channel Name Colour Manager
Mono Aux Channel Name Colour Manager
Stereo Aux Channel Name Colour Manager
Mono FX Send Channel Name Colour Manager
Stereo FX Send Channel Name Colour Manager
Main Channel Name Colour Manager
Mono Matrix Channel Name Colour Manager
Stereo Matrix Channel Name Colour Manager
FX Return Channel Name Colour Manager
DCA Channel Name Colour Manager
Monitor Channel Name Colour Manager
```

Metering and monitor objects:

```text
Metering Sources
DL Surface Meter Repeater
DL Surface Slave Meter Repeater %02d
Main PAFL Gains
Monitor Manager
Monitor Mixer
```

Configuration, patching, routing, and utility objects:

```text
MixerConfigurationSettings
Signal Generator Manager
Channel Selector Manager
DCA Levels and Mutes
Input Matrix
Mix Matrix
Patch Manager
Patch Order Manager
Patch Name Description Manager
PreAmp Option Manager
Stage Box Patch Manager
iLive Mix Rack
FX Mixer
FX Send Mixer
FX Manager %02d
```

## Surface Meter Object Names

The simulator names surface meter objects separately from the UDP meter-bank
stream. These names explain the red gain-reduction meters and threshold/output
meters seen in iLive Editor:

```text
Control Surface Main Meter Left
Control Surface Main Meter Right
Control Surface Gate Threshold Meter
Control Surface Comp Threshold Meter
Control Surface Limiter Threshold Meter
Control Surface Gate GR Meter
Control Surface Compressor GR Meter
Control Surface Limiter GR Meter
Control Surface Compressor OP Meter
Control Surface Limiter OP Meter
```

## Metering Java Classes And Enums

Relevant classes in `iLive_Editor.jar`:

```text
ciDRLiveMeteringMess
ciDRLiveMeteringRepeater
ciDRLiveMeteringRepeaterManager
```

`ciDRLiveMeteringMess` exposes these message constant names:

```text
M_METERING_MESSAGE1 ... M_METERING_MESSAGE11 = 0x8000 ... 0x800a
M_IDR_LIVE_METERS_ENABLE = 0x800b
IDR_LIVE_TOTAL_NUMBER_OF_METERS = 1310
NUMBER_OF_METERS_PER_INPUT = 11
NUMBER_OF_METERS_PER_MIX = 12
NUMBER_OF_INPUT_METERS = 704
NUMBER_OF_MIX_METERS = 384
NUMBER_OF_MONITOR_METERS = 16
NUMBER_OF_FX_METERS = 20
NUMBER_OF_RTA_METERS = 62
NUMBER_OF_FX_OUTPUT_METERS = 16
```

See `metering.md` for the decoded bank sizes, repeat parameter ids, input tap
bases, mix tap bases, and monitor meter bases.

Input meter enum names:

```text
INPUT_POST_DIGITAL_ATTEN
INPUT_POST_PEQ
INPUT_POST_COMP
INPUT_POST_LIMITER
INPUT_POST_DELAY
INPUT_POST_GATE_SC_FILTER
INPUT_POST_COMP_SC_FILTER
INPUT_POST_LIMITER_SC_FILTER
INPUT_GATE_GR
INPUT_COMP_GR
INPUT_LIMITER_GR
```

Mix meter enum names:

```text
MIX_EXT_IN_POST_DIGITAL_ATTEN
MIX_POST_MIX_MATRIX
MIX_POST_PEQ
MIX_POST_GEQ
MIX_POST_COMP
MIX_POST_LIMITER
MIX_POST_FADER_MUTE
MIX_POST_INSERT
MIX_POST_COMP_SC_FILTER
MIX_POST_LIMITER_SC_FILTER
MIX_POST_COMP_GR
MIX_POST_LIMITER_GR
```

Monitor meter enum names:

```text
PAFL_LEFT
PAFL_RIGHT
PAFL_MONO
TALKBACK
OSCILATOR
PAFL_EXT_INPUT_LEFT
PAFL_EXT_INPUT_RIGHT
```

FX unit meter enum names:

```text
FX_SEND_LEFT
FX_SEND_RIGHT
FX_SEND_MONO
FX_RETURN_LEFT_PRE_FADE_PRE_EQ
FX_RETURN_RIGHT_PRE_FADE_PRE_EQ
FX_LEFT_TAP
FX_RIGHT_TAP
FX_RETURN_LEFT_PRE_FADE_POST_EQ
FX_RETURN_RIGHT_PRE_FADE_POST_EQ
FX_DYNAMIC_FX_GR
```

FX output and RTA enum names:

```text
FX_OUTPUT_1 ... FX_OUTPUT_8
RTA_LEFT
RTA_RIGHT
```

## Processing Tap Object Names

The native simulator exposes object-name templates for the processing graph.
These match the tap-point language in iLive Editor.

Input-channel processing:

```text
Digital Attenuator Input Channel %02d
Direct Output, Input Channel %02d
Stereo Image Input Channel %02d - Intermediate
Highpass Filter Input Channel %02d
Highpass Filter Input Channel %02d - Intermediate
SCF Gate, Input Channel %02d
SCF Gate, Input Channel %02d - Intermediate
Gate, Input Channel %02d
Gate, Input Channel %02d - Intermediate
Parametric EQ, Input Channel %02d
Parametric EQ, Input Channel %02d - Intermediate
SCF Comp, Input Channel %02d
SCF Comp, Input Channel %02d - Intermediate
Compressor, Input Channel %02d
Compressor, Input Channel %02d - Intermediate
SCF Lim DeEss, Input Channel %02d
SCF Lim DeEss, Input Channel %02d - Intermediate
Limiter DeEss, Input Channel %02d
Limiter DeEss, Input Channel %02d - Intermediate
Insert, Input Channel %02d
Insert, Input Channel %02d - Intermediate
Input Delay
```

Mix-channel processing:

```text
Parametric EQ, Mix Channel %02d - Intermediate
SCF Comp, Mix Channel %02d - Intermediate
SCF Limiter DeEss, Mix Channel %02d - Intermediate
Graphic EQ, Mix Channel %02d - Intermediate
Compressor, Mix Channel %02d - Intermediate
Limiter, Mix Channel %02d - Intermediate
Insert, Mix Channel %02d - Intermediate
Mix Delay
PFL Delay
```

Generic mix-channel object templates:

```text
Compressor, %s Channel %02d %s
Limiter, %s Channel %02d %s
SCF Limiter %s Channel %02d %s
Output Trim, %s Channel %02d %s
Send Source Select, %s %02d %s
```

## Signal Generator

The signal generator object name is:

```text
Signal Generator Manager
```

Java message constant names:

```text
M_SIGNAL_TYPE_SELECT = 0x8000
M_FREQ_CONTROL       = 0x8001
M_GAIN_CONTROL       = 0x8002
M_SIG_GEN_MUTE       = 0x8003
SIGNAL_GENERATOR_NUMBER_OF_PARAMETERS
```

Signal type enum names:

```text
SIG_GEN_SINE
SIG_GEN_WHITE_NOISE
SIG_GEN_PINK_NOISE
SIG_GEN_BAND_PASS_NOISE
```

The simulator also contains this warning string:

```text
Signal Generator should not be store in a patch (because it's not mix config aware)
```

That implies signal-generator routing/control may have special handling outside
normal patch storage.

## Channel And Strip Naming Strings

These are likely display names or AHNet object-name templates used by the surface
strip system:

```text
Input %d
Mono Group %d
Stereo Group %d
Mono Aux %d
Stereo Aux %d
Mono FX Send %d
Stereo FX Send %d
Mono MTX %d
Stereo MTX %d
FX Return %d
DCA %d
Surface Strip, Input Channel %02d
Surface Strip, FX Send Mono Channel %02d
Surface Strip, FX Send Stereo Channel %02d
Surface Strip, FX Return Channel %02d
Surface Strip, Mix Channel %s %02d
Surface Strip, DCA Group %02d
```

## Next Probe Targets

High-value root lookups to add to `ahnet-probe.js`:

```text
MixerConfigurationSettings
Signal Generator Manager
Input Channel Name Colour Manager
Mono Group Channel Name Colour Manager
Stereo Group Channel Name Colour Manager
Mono Aux Channel Name Colour Manager
Stereo Aux Channel Name Colour Manager
Mono FX Send Channel Name Colour Manager
Stereo FX Send Channel Name Colour Manager
Main Channel Name Colour Manager
Mono Matrix Channel Name Colour Manager
Stereo Matrix Channel Name Colour Manager
FX Return Channel Name Colour Manager
DCA Channel Name Colour Manager
Monitor Channel Name Colour Manager
Main PAFL Gains
Channel Selector Manager
```

Suggested probe behaviour:

- lookup object by root name
- log assigned handle
- try passive subscribe/open variants already proven for metering and
  input-name managers
- dump all TCP responses with object, method, payload length, and raw payload
- keep extracted artifact findings separate from live-confirmed protocol maps

## Local Classfile Inspector

This repository includes a small helper used to recover constants without a Java
runtime:

```bash
python3 ilive-analysis/classdump.py iLiveEditor/Contents/Java/iLive_Editor.jar \
  com.allenheath.ilive.ciDRLiveMeteringMess
```

Set `CLASSDUMP_METHODS` to dump selected method bytecode:

```bash
CLASSDUMP_METHODS=GetParamPoint \
python3 ilive-analysis/classdump.py iLiveEditor/Contents/Java/iLive_Editor.jar \
  'com.allenheath.ilive.ciDRLiveMeteringMess$eInputMeterType'
```
