# Third-party notices

RobRun contains or depends on the following third-party components. This file
records provenance and license obligations; it is not legal advice.

## Microsoft Edge WebView2 SDK

- Location: `third_party/webview2`
- Version: 1.0.2792.45 (from `WebView2Loader.dll`)
- Copyright: Microsoft Corporation
- License: BSD-style license in `third_party/webview2/LICENSE.txt`

The SDK supplies the WebView2 headers, import library, and `WebView2Loader.dll`.
The WebView2 Runtime itself is a separate Microsoft component installed on the
target system. It is not redistributed here.

## kdmapper

- Location: `src/mapper/kdmapper`
- Upstream: https://github.com/TheCruZ/kdmapper
- License: MIT
- Local changes: removed the channel protocol and callback plumbing, replaced
  the interactive entry point with a payload-path argument, restricted the
  project to x64, added version resources, and cleaned logging. The PE mapping
  and vulnerable-driver bootstrap code remains substantially upstream.

MIT License

Copyright (c) 2021 TheCruZ

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Embedded Intel driver

`src/mapper/kdmapper/dependencies/resource/resource.hxx` embeds the signed Intel
driver used by kdmapper as its kernel bootstrap. It is not the RobRun payload.

```text
Size:     34,568 bytes
SHA-256:  4429F32DB1CC70567919D7D47B844A91CF1329A6CD116F582305F3B7B60CD60B
Signature: Valid, CN=Intel Corporation, OU=LAN Access Division,
           OU=Digital ID Class 3 - Microsoft Software Validation v2,
           O=Intel Corporation, L=Hillsboro, S=Oregon, C=US
```

The Intel driver is Intel's proprietary software. The kdmapper MIT license does
not grant rights to it. Microsoft's vulnerable driver blocklist and platform
security policy may prevent it from loading. Distribution and use of this driver
are the responsibility of the person assembling or running the package.

## Generated offset data

`src/overlay/robrun_offsets.h`, `src/overlay/robrun_sdk_offsets.h`, and the JSON
reports under `offsets/` are generated from game metadata and a CppSDK dump.
They contain field names, offsets, and source hashes, not game code or assets.
The rig JSON preserves mesh and bone provenance exported from offline assets.
Game names, assets, and trademarks remain the property of their owners.

## Runtime dependencies

The release package links against Windows system libraries and requires the
Microsoft Edge WebView2 Runtime. Neither is redistributed in this repository
except for `WebView2Loader.dll` from the SDK above.
