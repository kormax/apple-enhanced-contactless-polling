# Readers

Depending on the reader, ECP can be implemented in a couple of ways:
- If polling is handled by the reader firmware, it may be possible to [configure the ECP frame](#readers-with-configurable-ecp-support) via proprietary commands;
- If the hardware provides direct control over the polling loop, it is possible to [implement ECP in software](#hardware-with-low-level-nfc-access).

In case of [Core NFC](#apple-core-nfc), iOS chooses the frame depending on the type of reader session.


# Readers with configurable ECP support

On readers with built-in ECP support, it may be possible to configure the following via proprietary commands or a configuration file:
- The whole ECP frame, including the `6A` header ([SpringCore](#springcore), [TWN4](#twn4), [PN7161](#pn7161-nci));
- ECP payload starting with the version byte, without the `6A` header ([WalletMate II](#walletmate-ii));
- ECP2 payload starting with the configuration byte, without `6A 02` ([MagTek DynaFlex II Go](#magtek-dynaflex-ii-go));
- Individual parameters, such as TCI, terminal type and authentication requirement ([VTAP](#vtap)).

Readers and platforms:
- PC/SC and USB: [Apple Platform SSO](#apple-platform-sso), [ACS WalletMate](#acs-walletmate), [SpringCard](#springcard), [Paragon ID](#paragon-id);
- iOS: [Apple Core NFC](#apple-core-nfc);
- Android: [Reader Mode](#android-reader-mode);
- PC/SC and BLE: [HID](#hid);
- USB HID and RS232: [BALTECH](#baltech);
- USB and BLE: [MagTek DynaFlex II Go](#magtek-dynaflex-ii-go);
- Serial: [VTAP](#vtap), [TWN4](#twn4), [uFR Zero](#ufr-zero);
- NCI: [PN7161](#pn7161-nci).

In this section, unless mentioned otherwise, `6A 02 C3 02 02 02 FF FF` is used as an example of an [ECP2 frame](../README.md#frame-format), with `02 FF FF` being a placeholder TCI. Byte values are given in hex. CRC A/B is omitted.

<sub>Information on reader configuration commands was collected from [reader documentation and software analysis](#references). Command support depends on the firmware version. The commands haven't been tested on actual readers.</sub>


## Apple Platform SSO

Platform SSO uses the following proprietary command to configure external NFC readers to poll for AccessKey passes:

```text
E0 00 6A 02 LC ECP_DATA[LC] 00
```

`LC` specifies the length of `ECP_DATA`, excluding the trailing `Le` byte (`00`). It is unknown if the reader accepts other lengths or frame types, as so far only the following variation with 7 bytes of data has been encountered:

```text
E0 00 6A 02 07 02 CFG 02 02 T0 T1 T2 00
```

The version (`02`), terminal type (`02`, Access) and subtype (`02`) are fixed. Only the [configuration byte](../README.md#configuration-byte) and TCI vary. Example of changing the authentication requirement for the same TCI:

```text
Express allowed:         E0 00 6A 02 07 02 C3 02 02 02 FF FF 00
Authentication required: E0 00 6A 02 07 02 83 02 02 02 FF FF 00
```

macOS sends the command via `PC_to_RDR_Escape` and checks if the first byte of the response data is `90`.


## Apple Core NFC

When using an iPhone as a reader, the ECP frame sent by the device depends on the type of reader session:

| Reader session                                                                                                                                                                                                        | ECP frame        |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|
| Normal reader sessions ([NFCTagReaderSession](https://developer.apple.com/documentation/corenfc/nfctagreadersession), [NFCNDEFReaderSession](https://developer.apple.com/documentation/corenfc/nfcndefreadersession)) | IGNORE           |
| Background reading (iOS 17 onwards)                                                                                                                                                                                   | AIRDROP/NAMEDROP |
| VAS reading ([NFCVASReaderSession](https://developer.apple.com/documentation/corenfc/nfcvasreadersession))                                                                                                            | VASUPA           |
| Identity reading ([MobileDocumentReaderSession](https://developer.apple.com/documentation/proximityreader/mobiledocumentreadersession), ProximityReader)                                                              | IDENTITY         |


## Android Reader Mode

Starting with Android 17 (API level 37), supported Android devices can convey additional information to contactless targets by inserting non-standard frames called [Polling Loop Annotations](../README.md#polling-loop-annotations) into their polling loop.

This capability allows Android devices acting as readers to trigger ECP behavior on nearby Apple devices if the annotation matches a known ECP format.

To send an ECP frame, pass the whole frame to `enableReaderMode()` via [`EXTRA_READER_TECH_A_POLLING_LOOP_ANNOTATION`](https://developer.android.com/reference/android/nfc/NfcAdapter#EXTRA_READER_TECH_A_POLLING_LOOP_ANNOTATION).

```java
if (Build.VERSION.SDK_INT >= 37 && adapter.isReaderModeAnnotationSupported()) {
    Bundle extras = new Bundle();
    extras.putByteArray(NfcAdapter.EXTRA_READER_TECH_A_POLLING_LOOP_ANNOTATION,
            HexFormat.of().parseHex("6A02C3020202FFFF"));
    adapter.enableReaderMode(activity, callback, NfcAdapter.FLAG_READER_NFC_A, extras);
}
```

If the extra is omitted or set to `null`, the device uses its default polling loop, which may include an annotation. Passing an empty byte array (`new byte[0]`) disables annotations.

The maximum annotation length may vary by NFC controller vendor and firmware version. Google Pixel devices with ST NFC controllers appear to support annotations up to 14 bytes long, excluding the CRC. Some ECP frames are longer, such as the [16-byte ECP2 frame](#pn7161-nci) shown below.


## ACS WalletMate

ECP configuration commands are sent to the contactless slot of the reader. The control code used for `SCardControl` depends on the OS and driver:
- Windows: `003136B0`. Connection to the reader is opened with `SCARD_SHARE_DIRECT` and preferred protocols set to `0`;
- Linux/macOS: `42000DAC` (ACS driver).

### WalletMate II

WalletMate II uses the same command for reading and writing ECP configuration. In case of ECP2, the first byte after `LC` is the version byte. Both the `6A` header and trailing `Le` are omitted.

```text
Read:  E0 00 00 3B 00
Write: E0 00 00 3B LC 02 CFG TYPE SUBTYPE T0 T1 T2 EXTRA...
```

In case of a single TCI, `LC` is 4 bytes larger than the length specified in the lower 4 bits of `CFG`, as it also accounts for the version, configuration byte, type and subtype.

Example of a write command and expected readback without any additional data (`LC=07`, data length = 3):

```text
Write:    E0 00 00 3B 07 02 C3 02 02 02 FF FF
Readback:                02 C3 02 02 02 FF FF 90 00
```

In case of ECP1, both terminal type and mode are configured with a single command:

```text
E0 00 00 3B 04 01 TYPE 00 MODE
```

On readers with a serial interface, the command is sent in a `PC_to_RDR_Escape` message with slot number `00`. The checksum is calculated by XORing all bytes of the CCID message:

```text
02 [CCID message] CHECKSUM 03
```

### Original WalletMate

On the original WalletMate, separate commands are used to set ECP1 mode and terminal type, and to enable polling:

```text
Mode:   E0 00 00 3B 03 01 03 MODE
Type:   E0 00 00 3B 03 01 02 TYPE
Enable: E0 00 00 3B 03 01 01 01
```

Both versions of WalletMate use the following values for ECP1:

| Value | MODE            | TYPE             |
|-------|-----------------|------------------|
| 00    | App or Payment  | Payment          |
| 01    | App and Payment | Transit          |
| 02    | App Only        | Access           |
| 03    |                 | Wireless Handoff |
| 0F    |                 | Other            |


## HID

HID Signo and Bluetooth-equipped iCLASS SE/multiCLASS SE readers can be configured over BLE. On OMNIKEY 5427 CK the following properties can also be read and written via PC/SC:

| Property    | OID (hex)           | Value                                                                                     |
|-------------|---------------------|-------------------------------------------------------------------------------------------|
| TCI         | `03 01 07 01 70`    | 4 bytes, presumably terminal subtype followed by a 3-byte TCI. `00 00 00 00` disables ECP |
| Enforce TRA | `03 01 07 01 70 01` | `01` to require authentication, `00` otherwise                                            |

On OMNIKEY 5427 CK, SNMP messages are sent via `FF 70 07 6B` (`ProcessSNMPMessage`, tags `A0` / `94`). Each property is written as an OID and an OCTET STRING in a `SetRequest`.

Example of a single binding for subtype `02` and TCI `02 00 00`:

```text
30 0D
   06 05 03 01 07 01 70
   04 04 02 02 00 00
```

<sub>Writing these properties may require SNMP authentication and appropriate administrative privileges.</sub>


## SpringCard

### SpringCore

SpringCore readers store the whole ECP frame, starting with `6A`, in register `0239` (VASUP frame). Provided that configuration access is allowed, this register can be read and written using PC/SC escape commands even without a card in the field. Changes take effect after a reset.

```text
Read:   58 81 02 39
Write:  58 82 02 39 6A 02 C3 02 02 02 FF FF
Reset:  58 8E
```

Writing the frame alone does not enable ECP. Polling has to be enabled separately for NFC-A and NFC-B:

| Polling           | Read          | Change to byte 0 | Write                     |
|-------------------|---------------|------------------|---------------------------|
| NFC-A             | `58 81 02 3A` | Set bit 0        | `58 82 02 3A OPTIONS`     |
| NFC-B (ECP2 only) | `58 81 02 3B` | Set bit 1        | `58 82 02 3B OPTIONS AFI` |

As the whole register is written back, it's important to preserve the remaining bits of `OPTIONS` and, in case of NFC-B, the AFI byte. Clearing the corresponding bit disables ECP.

Socket Mobile S550 uses the same registers (`0239`, `023A` and `023B`).

It is also possible to temporarily change the frame by sending the following APDU to the contactless slot using `SCardTransmit`. In this case, reading register `0239` will still return the original frame.

Example with the default ECP1 frame (VAS only):

```text
FF FB F0 39 LC FRAME... 00
FF FB F0 39 05 6A 01 00 00 02 00
```

### H663 / E663

On H663/E663 readers with ECP support, polling is enabled by setting bit 0 of register `C9`, leaving the remaining bits intact. In the older manual this bit is marked as reserved.

```text
Read stored options:  58 0E C9
Temporary override:   58 8D C9 OPTIONS
Write stored options: 58 0D C9 OPTIONS
```


## BALTECH

On BALTECH readers, an ECP2 frame can be specified for a single NFC-A polling request or stored in EEPROM (key `0802`, value `25`).

Both commands omit the `6A` header. The following complete BRP frames use standard execution mode without a checksum. In this format, the flags byte (`0C`) is followed by a 2-byte command code, a 2-byte little-endian payload length and the payload.

```text
        Flags  Cmd    Length  Payload
Poll:   0C     13 0A  08 00   00 02 C3 02 02 02 FF FF
Read:   0C     00 08  03 00   08 02 25
Write:  0C     00 09  0B 00   08 02 25 07 02 C3 02 02 02 FF FF
```

In the polling command, set the first payload byte to `01` to also poll cards in HALT state. In the write command, `07` counts the bytes of the stored value, starting with the version byte `02`.

Over RS232, send the BRP frame directly. Over USB HID, the report ID is followed by a 2-byte little-endian length of the BRP frame, the frame itself and padding up to the full size of the report. The 8-byte read frame fits in report ID `01` (BRP frames of up to 12 bytes), while the 13-byte poll and 16-byte write frames use report ID `02` (up to 60 bytes).

<sub>It is yet to be verified if bit 6 of the [configuration byte](../README.md#configuration-byte) is inverted by the reader before transmission.</sub>


## Paragon ID

GEN5XX/CPL108 readers in CCID mode use the following PC/SC escape commands. Depending on the value of `S`, the same commands can be used to read or modify the configuration in RAM (`01`) or EEPROM (`00`):

```text
Read VASUP:       00 01 50 S
Write VASUP:      00 01 51 S N VALUE[N]
Read properties:  00 01 52 S
Write properties: 00 01 53 S A B
```

`N` is the length of `VALUE` (5 to 20 bytes). It is unknown if the `6A` header and CRC are included, so it makes sense to read the existing value first.

`A` and `B` specify polling behavior for NFC-A and NFC-B respectively:
- `00` - ECP disabled;
- `01` - ECP enabled;
- `03` - ECP enabled, RF field reset after sending the frame.

Example of enabling ECP for NFC-A only, without changing the frame or writing anything to EEPROM:

```text
00 01 50 01
00 01 52 01
00 01 53 01 01 00
00 01 52 01
```


## MagTek DynaFlex II Go

On DynaFlex II Go, the ECP2 frame can be specified for each transaction using tag `85` of the Start Transaction command (`10 01`).

The first two bytes of the frame (`6A 02`) are omitted, so the value starts with the [configuration byte](../README.md#configuration-byte). For example, the frame `6A 02 C3 02 02 02 FF FF` is passed as follows:

```text
85 06 C3 02 02 02 FF FF
```

`06` is the length of the value (3 to 18 bytes).


## VTAP

VTAP readers store their configuration in `config.txt`. Apart from editing the file directly, it is possible to read and change individual settings via the serial interface.

Serial commands are sent as ASCII strings terminated by a single CR or LF. For instance, the following commands return the TCI, authentication requirement and terminal type respectively:

```text
%AccessTCI
%AccessAuthRequired
%ECP2Mode
```

Example of configuring the reader to poll for Access passes with TCI `02FFFF`, requiring user authentication:

```text
$ECP2Mode=a
$AccessTCI=02FFFF
$AccessAuthRequired=1
?REBOOT
```

The first 3 commands modify `config.txt`. When editing the file directly, the same settings are used without the leading `$`. In both cases the reader has to be rebooted for the changes to take effect.

Setting `AccessAuthRequired=0` allows usage of express mode. For transit, `ECP2Mode=t` is used instead of `ECP2Mode=a`.

<sub>If the reader does not send ECP frames, check if `mDLMode` is enabled.</sub>


## TWN4

On TWN4, the ECP frame can be configured using parameter `2C` of Simple Protocol.

The following examples are for a reader running Simple Protocol in ASCII mode with CRC disabled. The first command sets the default ECP1 frame (VAS only). The second one is for ECP2, provided that the firmware supports it:

```text
0009082C056A0100000200
00090B2C086A02C3020202FFFF00
```

`00 09` is the command used to set parameters, followed by the length of the whole parameter list, including the terminating `00`. In case of parameter `2C`, the next byte is the length of the ECP frame itself.

Each command is terminated by CR. Expected response in case of success is `0001` followed by CR.


## uFR Zero

On uFR Zero, bit 3 of the first byte of discovery settings enables ECP polling. Automatic selection of the Apple VAS applet is enabled separately by bit 6 of the same byte.

The following command reads all 6 bytes of discovery settings via the binary serial interface:

```text
55 C3 AA 00 81 00 C4
```

To enable ECP, set bit 3 (`flags |= 0x08`). To disable it, clear the same bit (`flags &= 0xF7`). The remaining 5 bytes are left as is.

The write command is sent in 2 parts, starting with the following header:

```text
55 C4 AA 07 81 00 C4
```

After the reader acknowledges the command, all 6 bytes are sent, followed by a checksum. The checksum is calculated by XORing the 6 bytes, adding `07` and taking the lower byte of the result.

For instance, if the original value was `02 00 00 00 00 00`, the second part of the write command for enabling ECP would be:

```text
0A 00 00 00 00 00 11
```


## PN7161 (NCI)

PN7161 is a variant of PN7160 with built-in support for Apple ECP.

ECP configuration is performed using a proprietary NCI parameter `A0 6C`. The following `CORE_SET_CONFIG` command is sent to the controller after stopping discovery and before restarting it:

```text
20 02 22 01 A0 6C 1E LL FRAME... PADDING...
[Header] |  [Tag] |  |
         |        |  +-- NFC-B flag and ECP frame length
         |        +----- Parameter length
         +-------------- Number of parameters
```

The 34-byte NCI payload (`22`) contains a single parameter. Its 30-byte value (`1E`) starts with `LL`, followed by the ECP frame (including `6A` and the version byte, without CRC) and zero padding.

Bits 0–6 of `LL` specify the frame length in bytes. Bit 7 selects NFC-B when set. For an 8-byte frame, `LL` is `08` for NFC-A or `88` for NFC-B.

The following NFC-A example uses a 16-byte ECP2 frame (`LL=10`) and 13 bytes of padding. All 8 bytes of the reader group identifier are set to zero.

```text
20 02 22 01 A0 6C 1E 10
6A 02 CB 02 06 02 11 00
00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00
```

The whole command takes up 37 bytes. It is unknown if this parameter is saved to EEPROM and what other frame lengths are supported.

<sub>According to [NXP](https://www.nxp.com/docs/en/application-note/AN14431.pdf#page=6), on PN7160/PN7220 `TOTAL_DURATION` only specifies the duration of listen mode, so the interval between ECP frames can be different from this value.</sub>


# Hardware with low-level NFC access

Even if an NFC chip has no built-in support for ECP, it is possible to implement it in software, provided that the chip allows sending raw frames and you have control over the [polling loop](../README.md#polling).

In the NFC-A examples below, the reader sends an ECP frame after an unsuccessful REQA/WUPA attempt, while the field is still on.

| Hardware                          | Where to add ECP                                               |
|-----------------------------------|----------------------------------------------------------------|
| [PN532](#pn532)                   | After an unsuccessful `InListPassiveTarget` attempt            |
| [MFRC522](#mfrc522)               | In the polling loop, reusing the function that sends REQA/WUPA |
| [PN5180](#pn5180)                 | In `PN5180ISO14443::activateTypeA`                             |
| [ST25R3916(B)](#st25r3916b)       | In the NFC-A technology detection part of RFAL                 |
| [PCSCv2 readers](#pcscv2-readers) | In a transparent session, right after REQA/WUPA                |

When reusing the code that sends REQA/WUPA, there are a couple of things to take into account:
- REQA/WUPA are 7-bit frames, while all bytes of an ECP frame are sent in full;
- ECP requires a CRC. Depending on the configuration of the chip, it may have to be calculated and appended in software;
- The device does not respond to the ECP frame itself, so a timeout is expected when using a transceive function.


## Definitions

In case of [VAS or payment](../README.md#full-frame-examples), the frame is `6A 01 00 00 00`, or `6A 01 00 00 00 F6 F1` with CRC A appended.

The following definitions are used in the Python-like pseudocode below:

```
REQA = bytes([0x26])

FRAME = bytes.fromhex("6A 01 00 00 00")  # VAS or payment

def crc16a(data):
    w_crc = 0x6363
    for byte in data:
        byte = (byte ^ (w_crc & 0x00FF))
        byte = ((byte ^ (byte << 4)) & 0xFF)
        w_crc = ((w_crc >> 8) ^ (byte << 8) ^ (byte << 3) ^ (byte >> 4)) & 0xFFFF
    return bytes([w_crc & 0xFF, (w_crc >> 8) & 0xff])

def with_crc16a(data):
    return bytes(data) + crc16a(data)
```


## PN532

<p float="left">
  <img src="../assets/PN532.ECP.DEMO.webp" alt="ECP Access Home with PN532" width=200px>
</p>

PN532 is one of the most common NFC chips, with libraries available for most popular programming languages. It also has a UART interface, so a cheap USB to serial adapter is enough to connect it to a PC.

One of the main advantages of PN532, which sadly makes implementing ECP on it a bit more complicated, is that the chip takes care of most of the NFC protocol stack by itself.

### Implementing ECP

There are 2 ways of doing this:
1. Hacky, but simple way, retaining the ability to use built-in commands. A similar approach is used in the [nfcpy example](./implementations/nfcpy/README.md).
2. Hardcore way, working with registers directly and implementing anticollision and ISO-DEP by hand. This allows you to arrange the polling loop as you wish, including support for both NFC-A and NFC-B.

In the first case, `InListPassiveTarget` does most of the work for us. Apart from polling for a card, it also configures the registers needed to send an ECP frame.

For NFC-A, after an unsuccessful polling attempt, all that's left to do is to set the bit framing register (`633D`) to `00` (8 bits in the last byte) and send the frame with CRC A via `InCommunicateThru`:

```
RFCONFIGURATION = 0x32
WRITEREGISTER = 0x08

async def run(self):
    # Configure other stuff before, like SAM, timings, etc
    await self.execute(RFCONFIGURATION, [
        0x05, 0xff, 0x01,
        0x00 # This is crucial for ECP to work
    ])

    while True:
        targets = await self.in_list_passive_target(
            limit=1,
            type=NFCBaudrateModulation.A_106,
            timeout=1
        )

        if len(targets):
            """ Continue what you were intended to do """

        else:
            """ Here we are going to do ECP """
            # Set bit framing to 8 bits
            await self.execute(WRITEREGISTER, [
                # 0x633d - address of a bit framing register
                (0x633d >> 8) & 0xFF, 0x633d & 0xFF,
                # 0 means 8 bits in a last byte
                0x00
            ])
            # Send ECP frame (with CRC appended, calculated by you)
            await self.protocol.in_communicate_thru(with_crc16a(FRAME), timeout=0)
```

A timeout returned by `InCommunicateThru` after sending ECP can be ignored. The [nfcpy implementation](./implementations/nfcpy/broadcast_frame_contactless_frontend.py) adds the CRC itself. In order to try the same frame, set `broadcast` in [main.py](./implementations/nfcpy/main.py) to `"6A01000000"`.

### Potential problems

Most cheap PN532 modules I've encountered are clones of the ones made by Elechouse, less frequently Adafruit or Seeed Studio. At the time of testing, a genuine module cost around $20.

Out of ~10 clone modules I've tested, all were usable. The difference was in:
- Reading distance (field strength);
- Read stability (lack thereof);
- Power consumption.

Some modules were able to communicate with my iPhone at a distance of 0 to 8 cm, while others had a sweet spot between 1 and 3 cm, outside of which I'd get collision/protocol/parity errors.

Presumably, some manufacturers cheap out on resistors and inductors in the matching circuit. Even without a schematic, if you have a genuine module or a clone that works well, it's possible to compare the values of the SMD components and replace the ones that are off.

If you can afford it, I'd advise getting a genuine module. Saves you the hassle and supports the people who developed it in the first place.


## MFRC522

<p float="left">
   <img src="../assets/MFRC522.ECP.DEMO.webp" alt="ECP EMV-Transit Maestro with MFRC522" width=200px>
</p>

MFRC522 is one of the oldest and cheapest chips of the bunch. It only supports NFC-A, has a 64-byte FIFO and most of the protocol stack has to be implemented in software (which is actually a good thing in our case).

### Implementing ECP

Provided that the library already implements regular polling, the same function can be used for both REQA/WUPA and ECP. The only thing to watch out for is that some libraries hardcode the number of bits in the last byte to 7 when polling.

Example for a library with automatic CRC generation disabled:

```
def _set_bit_framing(self, bits):
    value = self.read_register(MFRC522Register.BIT_FRAMING) & 0b1111_1000
    bits = 8 if bits <= 0 else bits
    assert bits <= 8, "Cannot be more than 8 bits in a byte"
    self.write_register(MFRC522Register.BIT_FRAMING, value | (bits & 0b111))

def transceive(self, frame, bits_in_last_byte=8):
    return self.tocard(MFRC522Command.TRANSCEIVE, data=frame, bits=bits_in_last_byte)

def tocard(self, command: MFRC522Command, data, bits=8):
    self._set_bit_framing(bits)
    # Later, continue with the same implementation as in most libraries
    if command == MFRC522Command.MIFARE_AUTHENTICATE:
        irq_en = 0x12
        wait_irq = 0x10
    elif command == MFRC522Command.TRANSCEIVE:
        irq_en = 0x77
        wait_irq = 0x30
    # Code continues, skipping the rest

def run(self):
    while True:
        atqa = self.transceive(REQA, bits_in_last_byte=7)
        if atqa:
            """ Do the anticollision as given in library """
        else:
            self.transceive(with_crc16a(FRAME), bits_in_last_byte=8)
```

### Potential problems

All of the affordable MFRC522 modules I've come across were made by unknown manufacturers. Most of the issues are similar to the ones described for [PN532](#potential-problems), so are the possible solutions.

One of the modules would not work with any battery-powered device. As soon as a long frame was sent, the reader would report a protocol/collision/parity error. Could be a faulty crystal or a really poor matching circuit.

There is also a black variant with a smaller antenna. The couple of black modules I tested were more stable than the blue ones, although the operating range was smaller.

Unless you already have one lying around or are interested in this particular chip, I'd go with PN532. If you do plan on buying an MFRC522 module, fork out a bit of spare cash and buy 2 or 3, preferably including a black one.


## PN5180

<p float="left">
    <img src="../assets/PN5180.ECP.DEMO.webp" alt="ECP EMV-Transit Ventra with PN5180" width=200px>
</p>

PN5180 supports NFC-A, B, F, V and a couple of proprietary protocols. As with MFRC522, most of the protocol stack has to be implemented in software. At the time of testing there weren't too many example projects available for this chip, so I wouldn't recommend it to a novice.

### Implementing ECP

In the [PN5180 Arduino library](https://github.com/ATrappmann/PN5180-Library), `PN5180ISO14443::activateTypeA` already has a parameter called `kind`, which determines whether a REQA or WUPA is sent.

It's enough to add a third option for ECP. In this example CRC A is included in the frame, as automatic CRC generation is assumed to be disabled for REQA/WUPA:

```
if (kind <= 1) {
    cmd[0] = (kind == 0) ? 0x26 : 0x52;
    if (!sendData(cmd, 1, 0x07))
        return 0;
} else if (kind == 2) {
    uint8_t frame[] = {0x6a, 0x01, 0x00, 0x00, 0x00, 0xf6, 0xf1};
    sendData(frame, sizeof(frame), 0x00);
    return 0;
}
// Rest of the code as is
```

If no tag was found after a regular REQA/WUPA attempt, the same method is called once again with `kind=2`.

### Potential problems

All of the ~$5 PN5180 modules I bought on AliExpress had the same [problem with the clock crystal](https://github.com/ATrappmann/PN5180-Library/issues/8). They came with a 27.00 MHz crystal instead of a 27.12 MHz one.

A passive card will happily operate at the frequency provided by the reader. An iPhone or Apple Watch, on the other hand, would go out of sync after a couple of bytes, resulting in collision/protocol/parity errors.

In case of those modules, the fix was to desolder the original crystal and replace it with a 27.12 MHz SMD one.

As far as communication quality goes, those PN5180 modules fare better than an average PN532 module, but a bit worse than the best PN532 I have. Presumably this also comes down to the manufacturer's choice of components.


## ST25R3916(B)

<p float="left">
    <img src="../assets/ST25R3916.ECP.DEMO.webp" alt="ECP Transit Clipper with ST25R3916 on Flipper Zero" width=200px>
</p>

ST25R3916 is the chip used in Flipper Zero. It supports all common NFC modes and a couple of proprietary ones.

According to the internet, there's a separate HAL with ECP support, but it's only given to the "correct" people, so it's not the way we roll.

### Implementing ECP

Writing a second polling implementation just for ECP would be a bit wasteful, as the existing one can be modified in a single place.

In `lib/ST25RFAL002/source/rfal_nfc.c`, ECP-A can be added right after the `Passive NFC-A Technology Detection` part. This can be done either by adding a separate polling block similar to the one for NFC-A, or by simply adding an `else` in case no NFC-A device was found:

```
// Approximate line 992
if(err == ERR_NONE) {
    gNfcDev.techsFound |= RFAL_NFC_POLL_TECH_A;
}
else {
    uint8_t rx_data[1] = {0};
    uint16_t rx_len = 0;
    uint8_t frame[7] = {0x6a, 0x01, 0x00, 0x00, 0x00, 0xf6, 0xf1};
    uint8_t frame_len = 7;

    rfalTransceiveBitsBlockingTxRx(
        frame,
        frame_len * 8,
        rx_data,
        0,
        &rx_len,
        RFAL_TXRX_FLAGS_AGC_ON | RFAL_TXRX_FLAGS_CRC_TX_MANUAL,
        6780 // 13560U for 1 ms
    );
}
```

This is a quick and dirty implementation for NFC-A with a hardcoded frame. A proper one would allow configuring the frame from the higher layers, take care of the timings and support both NFC-A and NFC-B.


## PCSCv2 readers

Some PC/SC readers support transparent sessions, described in the [PC/SC Part 3 supplement for contactless cards](https://pcscworkgroup.com/Download/Specifications/pcsc3_v2.02.00_sup2.pdf#page=13).  
During such a session, the reader stops polling on its own and lets the application send raw frames, so the polling loop, including ECP, can be implemented on the host.

### Implementing ECP

The following commands are used, sent via `SCardControl` or directly as CCID escape commands:

| Command       | Name                 | Usage                                                        |
|---------------|----------------------|--------------------------------------------------------------|
| `FF C2 00 00` | Manage Session       | Starting or ending a session, turning the RF field on or off |
| `FF C2 00 01` | Transparent Exchange | Sending raw frames, such as REQA/WUPA and ECP                |
| `FF C2 00 02` | Switch Protocol      | Selecting NFC-A or NFC-B, activating a card                  |

The overall flow is as follows:
1. Start a session and turn the RF field on;
2. Switch to NFC-A without activating a card;
3. Send REQA/WUPA (7 bits, no CRC) and ECP (full bytes, with CRC) in a loop until a device responds;
4. Perform anticollision and activation, either with raw frames or using `Switch Protocol`;
5. End the session when done, so that the reader resumes its own polling.

### Potential problems

Transparent session implementations are often bugged and differ between readers:
- Endianness of some values may be interpreted incorrectly;
- Some combinations of tags or commands may not be supported;
- The number of bytes that can be sent in a single frame may be limited;
- Some readers reset the RF field when switching protocols, while others don't.


# Traces

The following frames were encountered in the [polling traces](./traces/) collected using an iPhone 14 Pro Max running iOS 17 as a reader:

| ECP frame | Data (without CRC A)                        | NFC-A traces                                                                                                                                             |
|-----------|---------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| IGNORE    | `6A 01 CF 00 00`                            | NDEF: [1](./traces/apple_iphone14pm_ios17_ndefreadersession_nfca_1.log), [2](./traces/apple_iphone14pm_ios17_ndefreadersession_nfca_2.log)               |
| NAMEDROP  | `6A 02 89 05 00 01 00 01 XX XX XX XX XX XX` | [1](./traces/apple_iphone14pm_ios17_backgroundreadersession_nfca_1.log), [2](./traces/apple_iphone14pm_ios17_backgroundreadersession_nfca_2.log)         |
| IDENTITY  | `6A 02 81 03 00 00`                         | [1](./traces/apple_iphone14pm_ios17_mobiledocumentreadersession_nfca_1.log), [2](./traces/apple_iphone14pm_ios17_mobiledocumentreadersession_nfca_2.log) |

<sub>The background reading traces are annotated as AirDrop. The frames themselves match the [NameDrop example](../README.md#full-frame-examples). The last 6 bytes differ between the 2 captures.</sub>

For NDEF reading, traces are also available for NFC-B ([1](./traces/apple_iphone14pm_ios17_ndefreadersession_nfcb_1.log), [2](./traces/apple_iphone14pm_ios17_ndefreadersession_nfcb_2.log)), NFC-F ([1](./traces/apple_iphone14pm_ios17_ndefreadersession_nfcf_1.log), [2](./traces/apple_iphone14pm_ios17_ndefreadersession_nfcf_2.log)) and NFC-V ([1](./traces/apple_iphone14pm_ios17_ndefreadersession_nfcv_1.log), [2](./traces/apple_iphone14pm_ios17_ndefreadersession_nfcv_2.log)).

For instance, here's a part of the [NFC-A polling loop](./traces/apple_iphone14pm_ios17_ndefreadersession_nfca_1.log) of `NFCNDEFReaderSession`:

```text
      Start |        End | Src | Data (! denotes parity error)                                           | CRC | Annotation
------------+------------+-----+-------------------------------------------------------------------------+-----+--------------------
          0 |       1056 | Rdr |26(7)                                                                    |     | REQA
      10768 |      18928 | Rdr |6a  01  cf  00  00  ab  b1                                               |  ok | ECP1
    4721072 |    4722128 | Rdr |26(7)                                                                    |     | REQA
    4731840 |    4740000 | Rdr |6a  01  cf  00  00  ab  b1                                               |  ok | ECP1
```

Just like in the [examples above](#hardware-with-low-level-nfc-access), a 7-bit REQA is followed by an ECP frame. In this case the last 2 bytes (`AB B1`) are CRC A.

Timestamps are given in NFC carrier periods, as in Proxmark3 logs. To get the time in milliseconds, use `(value / 13560000) * 1000`. In the above example, the delay between the end of REQA and the start of ECP-A is `(10768 - 1056) / 13560`, or ~0.72 ms.

Files are named as follows, with `x` used for unknown values:

```text
{brand}_{device}_{software}_{implementation}_{technology}_{index}.log
```

If you manage to collect traces of other polling loops, especially those of actual transit readers, extra samples would be appreciated.


# Notes

I'm not affiliated with any of the hardware manufacturers mentioned here and have no financial or any other interest in them. All info is provided for informational purposes only.

In case you have information about other chip types that you've successfully implemented ECP on, feel free to expand this document with tips, or provide confirmation via an Issue or a PR. Any help would be appreciated.

If you have a demo implementation in any language, feel free to add it to the [implementations](./implementations/) directory.


# References

- Reader configuration:
  - Apple: static analysis of `PlatformSSOCore` / `POSmartCardHelper.sendECPToAllReadersWithAuthRequired:tciData:` and the CryptoTokenKit escape path in macOS 27.0.1, 27.2 and 27.3 beta;
  - HID: [Reader Manager](https://www.hidglobal.com/products/reader-manager), [ECP configuration and Enforce TRA](https://device.report/m/382561cc33f57cbd0099e89873d04a904cc839340d51e2a9fa3c0c803195f598.pdf#page=31);
  - ACS: [WalletMate](https://www.acs.com.hk/en/products/548/walletmate-mobile-wallet-nfc-reader-apple-vas-google-smart-tap-certified/) and [WalletMate II](https://www.acs.com.hk/en/products/641/);
  - SpringCard: [SpringCore frame register](https://docs.springcard.com/books/SpringCore/Non_volatile_memory/Configuration/Contactless/VASUP_frame), [Direct Protocol](https://docs.springcard.com/books/SpringCore/PCSC_Operation/Direct_Protocol), [H663 developer reference PMD2271-BF](https://files.springcard.com/pub/%5Bpmd2271-bf%5D_developer_reference_manual_EN.pdf), and MultiConf 21.10 configuration models;
  - Socket Mobile: [S550 register definitions](https://github.com/springcard/springcore-xmlfiles/blob/557df6017f21976e94000e1db6bdeab3bf6575cb/xmls/socket-mobile-s550.xml#L789);
  - BALTECH: [VASUP-A polling command](https://docs.baltech.de/refman/cmds/iso14a/requestvasup.html), [VASUP-A configuration](https://docs.baltech.de/refman/cfg/project/vhlsettings/iso14avasup.html), [BRP example frames](https://docs.baltech.de/developers/brp-example-frames.html) and [USB HID reports](https://docs.baltech.de/developers/usb-hid-transfer-layer-brp.html);
  - MagTek: [DynaFlex II Go command reference](https://www.magtek.com/content/documentationfiles/d998200597.pdf#page=111), p. 111;
  - REYAX: [RYRR30D AT command guide](https://reyax.com/upload/products_download/download_file/RYRR30D_AT_Command.pdf#page=4), `AT+APPLE`, p. 4;
  - VTAP: [Access settings](https://help.vtapnfc.com/en/Content/VTAP-Commands/Config-txt-Access-settings.htm) and [remote-management commands](https://help.vtapnfc.com/en/Content/VTAP-Commands/Remote-mgmt-commands.htm);
  - TWN4: Simple Protocol DocRev26, pp. 10–14, and parameter 44 in `twn4.sys.h`;
  - Paragon ID: [CNA/Keyple GEN5XX PC/SC plugin](https://github.com/calypsonet/keyple-plugin-cna-paragonid-gen5xx-pcsc-jvm-lib/tree/4f96d300caabf2f677b9738280110a46a953c3ea), especially `FirmwareCscCommandId`, `ParagonIDGen5xxDeviceAdapter` and `EcpProperties`;
  - Digital Logic: [uFR Zero specific features](https://www.d-logic.com/docs/uFCoder-API/group___reader_and_library__u_f_r_zero_specific_features.html) and the native uFCoder encoders in Smart Tap Terminal 1.3.0.0;
  - PN7161: [PN7160/PN7161 datasheet](https://www.nxp.com/docs/en/data-sheet/PN7160_PN7161.pdf), [ECP configuration and discovery lifecycle](https://github.com/rednblkx/homekey-esp32/blob/e73fbe9915b75b5b7596dd6a00bcb44eea7b6793/main/Pn7160Reader.cpp) and [NCI command transport](https://github.com/rednblkx/pn7160/blob/db5cb56b2ccfbaa4c30879043a3597bd6c7d53c8/src/pn7160.cpp).
- Hardware manufacturers:
  - [Elechouse](https://www.elechouse.com) - PN532, PN7150;
  - [Seed Studio](https://www.seeedstudio.com) - PN532;
  - [Adafruit](https://www.adafruit.com) - PN532.
- Marketplaces:
  - Amazon;
  - AliExpress.
- Resources that helped with research:
  - [PC/SC Part 3 - Supplemental Document for Contactless ICCs](https://pcscworkgroup.com/Download/Specifications/pcsc3_v2.02.00_sup2.pdf) - describes transparent sessions;
  - [PN5180 crystal oscillator problem](https://github.com/ATrappmann/PN5180-Library/issues/8);
- Libraries:
  - [MFRC522 Micropython](https://github.com/wendlers/micropython-mfrc522/tree/master);
  - [MFRC522 Arduino](https://github.com/miguelbalboa/rfid);
  - [PN532 Arduino Elechouse](https://github.com/elechouse/PN532);
  - [PN532 Arduino SeedStudio](https://github.com/Seeed-Studio/PN532);
  - [PN532 CircuitPython Adafruit](https://github.com/adafruit/Adafruit_CircuitPython_PN532);
  - [PN5180 Arduino](https://github.com/ATrappmann/PN5180-Library) - source for the PN5180 example; archived, don't bother the author please;
  - [libnfc](https://github.com/nfc-tools/libnfc) - contains implementations for many types of NFC chips;
  - [nfcpy](https://github.com/nfcpy/nfcpy) - contains PN532 and other chip implementation for PC.
