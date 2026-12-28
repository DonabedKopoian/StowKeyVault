# Third-party notices

StowKey Vault includes the components below. Each stays under its own license, which is not replaced or narrowed by the terms of
StowKey Vault. This file is shown in the app, whose viewer does not follow links, so each address is written out.

## Components

- **.NET MAUI** (Microsoft.Maui.Controls). App shell and platform access. Copyright (c) Microsoft Corporation. MIT License (https://licenses.nuget.org/MIT).
- **ASP.NET Core Components and Blazor WebView** (Microsoft.AspNetCore.Components.Web, Microsoft.AspNetCore.Components.WebView.Maui). User interface. Copyright (c) Microsoft Corporation. MIT License.
- **Microsoft.Extensions** (DependencyInjection.Abstractions, Logging.Debug). Dependency injection and debug logging. Copyright (c) Microsoft Corporation. MIT License.
- **.NET runtime** (https://github.com/dotnet/runtime). Runs the app; part of every package. Copyright (c) .NET Foundation and Contributors. MIT License.
- **Autofac** (https://autofac.org). Dependency injection container. Copyright (c) 2015 Autofac Contributors. MIT License.
- **Konscious.Security.Cryptography** (Argon2, Blake2; https://github.com/kmaragon/Konscious.Security.Cryptography). Argon2id key derivation. Copyright (c) 2024 Keef Aragon. MIT License.
- **Markdig** (https://github.com/xoofx/markdig). Rendering notes written in Markdown. Copyright (c) Alexandre Mutel. BSD 2-Clause License (https://licenses.nuget.org/BSD-2-Clause).
- **Realm** (https://github.com/realm/realm-dotnet). Encrypted local database. Copyright (c) 2025 Realm Inc. Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0).
- **MongoDB.Bson** (https://www.mongodb.com/docs/drivers/csharp/). Used by Realm. Copyright (c) 2010-present MongoDB Inc. Apache License 2.0.
- **Remotion.Linq** (re-linq). Used by Realm. Copyright (c) rubicon IT GmbH, www.rubicon.eu. Apache License 2.0.
- **Yubico.YubiKey SDK** (Yubico.YubiKey, Yubico.Core, Yubico.NativeShims; https://github.com/Yubico/Yubico.NET.SDK). Hardware security key support. Copyright (c) Yubico. Apache License 2.0.
- **OpenSSL** (https://www.openssl.org). Inside the Yubico library on Windows and the Realm library on Android. Copyright (c) The OpenSSL Project Authors. Apache License 2.0.
- **System.Formats.Cbor** (https://github.com/dotnet/runtime). Reading and writing the CBOR messages a security key speaks (CTAP2). Copyright (c) Microsoft Corporation. MIT License.
- **Google Tink for Android** (Xamarin.Google.Crypto.Tink.Android; Android builds only, a transitive dependency of the MAUI Android packages). Android platform cryptography support. Copyright (c) Google LLC. Apache License 2.0.
- **ZXing.Net** (https://github.com/micjahn/ZXing.Net; Android and Windows builds). Reading an authenticator's QR code from a camera frame or the screen. Copyright (c) Michael Jahn; ported from ZXing, Copyright (c) the ZXing authors. Apache License 2.0.
- **AndroidX CameraX** (Xamarin.AndroidX.Camera.Camera2, Camera.Lifecycle and Camera.View, with Guava ListenableFuture and AutoValue annotations; Android builds only; https://developer.android.com/jetpack/androidx/releases/camera). The camera view for scanning an authenticator's QR code. Copyright (c) The Android Open Source Project; Guava and AutoValue Copyright (c) Google LLC. Apache License 2.0. The .NET bindings: Copyright (c) Microsoft Corporation, MIT License.
- **Other Android libraries** (Android builds only): the remaining AndroidX libraries, Copyright (c) The Android Open Source Project; Material Components and Guava, Copyright (c) Google LLC; the Kotlin libraries and JetBrains annotations, Copyright (c) JetBrains s.r.o. and Kotlin contributors; the annotations of JSpecify, Error Prone and FindBugs JSR-305, Copyright (c) their authors. Used by .NET MAUI. Apache License 2.0; Microsoft's packaging of them, MIT License.
- **Glide** (https://github.com/bumptech/glide; Android builds only). Used by .NET MAUI. Copyright 2014 Google, Inc. All rights reserved. BSD 2-Clause License, MIT License and Apache License 2.0.
- **Gson** (https://github.com/google/gson; Android builds only). Used by .NET MAUI. Copyright 2008 Google Inc. Apache License 2.0.
- **CommunityToolkit.Diagnostics** (https://github.com/CommunityToolkit/dotnet). Used by the Yubico SDK. Copyright (c) .NET Foundation and Contributors. MIT License.
- **Microsoft.IO.RecyclableMemoryStream** (https://github.com/Microsoft/Microsoft.IO.RecyclableMemoryStream; Windows builds only). Used by .NET MAUI. Copyright (c) Microsoft Corporation. MIT License.
- **Microsoft Edge WebView2** (https://aka.ms/webview; Windows builds only). Shows the app's pages. Copyright (C) Microsoft Corporation. BSD 3-Clause License, below. Contains Antlr3.Runtime and StringTemplate4, Copyright (c) 2011 The ANTLR Project, under a BSD 3-Clause License of the same terms.
- **Windows App SDK** (https://aka.ms/windowsappsdk; Windows builds only), with the parts Microsoft ships inside it, ONNX Runtime (MIT License) and DirectML among them. The app's window. Copyright (c) Microsoft Corporation. Microsoft Software License Terms.
- **Win2D** (http://go.microsoft.com/fwlink/?LinkID=519078; Windows builds only). Used by .NET MAUI. Copyright (c) Microsoft Corporation. Microsoft Software License Terms.
- **Bootstrap 5.3.3** (https://getbootstrap.com). Base stylesheet. Copyright 2011-2024 The Bootstrap Authors. MIT License (https://github.com/twbs/bootstrap/blob/main/LICENSE).
- **Feather** (https://feathericons.com). Interface icons, some of them modified. Copyright (c) 2013-2023 Cole Bemis. MIT License.
- **Lucide** (https://lucide.dev). Some note toolbar and secret list icons. Copyright (c) Lucide Contributors 2022; portions Copyright (c) Cole Bemis 2013-2022 as part of Feather (MIT). ISC License.
- **EFF Large Wordlist for Passphrases** (https://www.eff.org/deeplinks/2016/07/new-wordlists-random-passphrases). Passphrase generator word list. Electronic Frontier Foundation. Creative Commons Attribution 3.0 United States (https://creativecommons.org/licenses/by/3.0/us/).
- **BIP-39 English word list** (https://github.com/trezor/python-mnemonic). Recognizing the words of a crypto wallet's recovery phrase; kept as a table of each word's hash, in the list's order. Copyright (c) 2013-2016 Pavol Rusnak. MIT License.
- **SecLists** (https://github.com/danielmiessler/SecLists). Recognizing common passwords, which are refused for a new vault; kept as a sorted table of the first bytes of each one's hash. Copyright (c) 2018 Daniel Miessler. MIT License.
- **List of Dirty, Naughty, Obscene, and Otherwise Bad Words** (https://github.com/LDNOOBW/List-of-Dirty-Naughty-Obscene-and-Otherwise-Bad-Words), English list. Keeping offensive words out of generated text. Changed: words of 3 to 24 letters, lowercase, letters only, kept as a sorted table of the first bytes of each one's hash. Copyright 2012-2020 Shutterstock, Inc. Creative Commons Attribution 4.0 International (https://creativecommons.org/licenses/by/4.0/).

## EFF Large Wordlist for Passphrases

- Used in: DCK.Utilities.RandomObjects, WordLists/eff_large_wordlist.txt (embedded in the assembly, exposed as BuiltInWordList.Words).
- Author: Electronic Frontier Foundation (EFF).
- Source: https://www.eff.org/files/2016/07/18/eff_large_wordlist.txt
- License: Creative Commons Attribution 3.0 United States (CC BY 3.0 US).
- Changes: the leading dice-roll number on each line was removed, leaving one word per line. One offensive term was replaced with an inoffensive one; the list is otherwise unmodified.

## Apache License 2.0 components

Every component above marked Apache License 2.0 is licensed under the Apache License, Version 2.0, which you may read at
https://www.apache.org/licenses/LICENSE-2.0. They are used unmodified. Its terms:

TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

1. Definitions.

"License" shall mean the terms and conditions for use, reproduction, and distribution as defined by Sections 1 through 9 of this document.

"Licensor" shall mean the copyright owner or entity authorized by the copyright owner that is granting the License.

"Legal Entity" shall mean the union of the acting entity and all other entities that control, are controlled by, or are under common
control with that entity. For the purposes of this definition, "control" means (i) the power, direct or indirect, to cause the direction
or management of such entity, whether by contract or otherwise, or (ii) ownership of fifty percent (50%) or more of the outstanding
shares, or (iii) beneficial ownership of such entity.

"You" (or "Your") shall mean an individual or Legal Entity exercising permissions granted by this License.

"Source" form shall mean the preferred form for making modifications, including but not limited to software source code, documentation
source, and configuration files.

"Object" form shall mean any form resulting from mechanical transformation or translation of a Source form, including but not limited to
compiled object code, generated documentation, and conversions to other media types.

"Work" shall mean the work of authorship, whether in Source or Object form, made available under the License, as indicated by a copyright
notice that is included in or attached to the work (an example is provided in the Appendix below).

"Derivative Works" shall mean any work, whether in Source or Object form, that is based on (or derived from) the Work and for which the
editorial revisions, annotations, elaborations, or other modifications represent, as a whole, an original work of authorship. For the
purposes of this License, Derivative Works shall not include works that remain separable from, or merely link (or bind by name) to the
interfaces of, the Work and Derivative Works thereof.

"Contribution" shall mean any work of authorship, including the original version of the Work and any modifications or additions to that
Work or Derivative Works thereof, that is intentionally submitted to Licensor for inclusion in the Work by the copyright owner or by an
individual or Legal Entity authorized to submit on behalf of the copyright owner. For the purposes of this definition, "submitted" means
any form of electronic, verbal, or written communication sent to the Licensor or its representatives, including but not limited to
communication on electronic mailing lists, source code control systems, and issue tracking systems that are managed by, or on behalf of,
the Licensor for the purpose of discussing and improving the Work, but excluding communication that is conspicuously marked or otherwise
designated in writing by the copyright owner as "Not a Contribution."

"Contributor" shall mean Licensor and any individual or Legal Entity on behalf of whom a Contribution has been received by Licensor and
subsequently incorporated within the Work.

2. Grant of Copyright License. Subject to the terms and conditions of this License, each Contributor hereby grants to You a perpetual,
worldwide, non-exclusive, no-charge, royalty-free, irrevocable copyright license to reproduce, prepare Derivative Works of, publicly
display, publicly perform, sublicense, and distribute the Work and such Derivative Works in Source or Object form.

3. Grant of Patent License. Subject to the terms and conditions of this License, each Contributor hereby grants to You a perpetual,
worldwide, non-exclusive, no-charge, royalty-free, irrevocable (except as stated in this section) patent license to make, have made, use,
offer to sell, sell, import, and otherwise transfer the Work, where such license applies only to those patent claims licensable by such
Contributor that are necessarily infringed by their Contribution(s) alone or by combination of their Contribution(s) with the Work to
which such Contribution(s) was submitted. If You institute patent litigation against any entity (including a cross-claim or counterclaim
in a lawsuit) alleging that the Work or a Contribution incorporated within the Work constitutes direct or contributory patent
infringement, then any patent licenses granted to You under this License for that Work shall terminate as of the date such litigation is
filed.

4. Redistribution. You may reproduce and distribute copies of the Work or Derivative Works thereof in any medium, with or without
modifications, and in Source or Object form, provided that You meet the following conditions:

(a) You must give any other recipients of the Work or Derivative Works a copy of this License; and

(b) You must cause any modified files to carry prominent notices stating that You changed the files; and

(c) You must retain, in the Source form of any Derivative Works that You distribute, all copyright, patent, trademark, and attribution
notices from the Source form of the Work, excluding those notices that do not pertain to any part of the Derivative Works; and

(d) If the Work includes a "NOTICE" text file as part of its distribution, then any Derivative Works that You distribute must include a
readable copy of the attribution notices contained within such NOTICE file, excluding those notices that do not pertain to any part of the
Derivative Works, in at least one of the following places: within a NOTICE text file distributed as part of the Derivative Works; within
the Source form or documentation, if provided along with the Derivative Works; or, within a display generated by the Derivative Works, if
and wherever such third-party notices normally appear. The contents of the NOTICE file are for informational purposes only and do not
modify the License. You may add Your own attribution notices within Derivative Works that You distribute, alongside or as an addendum to
the NOTICE text from the Work, provided that such additional attribution notices cannot be construed as modifying the License.

You may add Your own copyright statement to Your modifications and may provide additional or different license terms and conditions for
use, reproduction, or distribution of Your modifications, or for any such Derivative Works as a whole, provided Your use, reproduction,
and distribution of the Work otherwise complies with the conditions stated in this License.

5. Submission of Contributions. Unless You explicitly state otherwise, any Contribution intentionally submitted for inclusion in the Work
by You to the Licensor shall be under the terms and conditions of this License, without any additional terms or conditions.
Notwithstanding the above, nothing herein shall supersede or modify the terms of any separate license agreement you may have executed with
Licensor regarding such Contributions.

6. Trademarks. This License does not grant permission to use the trade names, trademarks, service marks, or product names of the Licensor,
except as required for reasonable and customary use in describing the origin of the Work and reproducing the content of the NOTICE file.

7. Disclaimer of Warranty. Unless required by applicable law or agreed to in writing, Licensor provides the Work (and each Contributor
provides its Contributions) on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied, including,
without limitation, any warranties or conditions of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A PARTICULAR PURPOSE. You are
solely responsible for determining the appropriateness of using or redistributing the Work and assume any risks associated with Your
exercise of permissions under this License.

8. Limitation of Liability. In no event and under no legal theory, whether in tort (including negligence), contract, or otherwise, unless
required by applicable law (such as deliberate and grossly negligent acts) or agreed to in writing, shall any Contributor be liable to You
for damages, including any direct, indirect, special, incidental, or consequential damages of any character arising as a result of this
License or out of the use or inability to use the Work (including but not limited to damages for loss of goodwill, work stoppage, computer
failure or malfunction, or any and all other commercial damages or losses), even if such Contributor has been advised of the possibility
of such damages.

9. Accepting Warranty or Additional Liability. While redistributing the Work or Derivative Works thereof, You may choose to offer, and
charge a fee for, acceptance of support, warranty, indemnity, or other liability obligations and/or rights consistent with this License.
However, in accepting such obligations, You may act only on Your own behalf and on Your sole responsibility, not on behalf of any other
Contributor, and only if You agree to indemnify, defend, and hold each Contributor harmless for any liability incurred by, or claims
asserted against, such Contributor by reason of your accepting any such warranty or additional liability.

END OF TERMS AND CONDITIONS

## MIT License

The text below applies to every component above marked MIT License, each under its own copyright line given there.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the
"Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to
the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY
CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## BSD 2-Clause License (Markdig and Glide)

Markdig: Copyright (c) 2016-2026, Alexandre Mutel. All rights reserved.

Glide: Copyright 2014 Google, Inc. All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions
are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the
documentation and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON
ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE
USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## BSD 3-Clause License (Microsoft Edge WebView2)

Copyright (C) Microsoft Corporation. All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are
met:

- Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.

- Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the
documentation and/or other materials provided with the distribution.

- The name of Microsoft Corporation, or the names of its contributors may not be used to endorse or promote products derived from this
software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON
ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE
USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## ISC License (Lucide)

Copyright (c) for portions of Lucide are held by Cole Bemis 2013-2022 as part of Feather (MIT). All other copyright (c) for Lucide are
held by Lucide Contributors 2022.

Permission to use, copy, modify, and/or distribute this software for any purpose with or without fee is hereby granted, provided that the
above copyright notice and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY
DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION,
ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.

## Other components

The .NET runtime, the MAUI platform packages and their transitive dependencies are distributed by Microsoft, mostly under the MIT License.
The complete list for a given build is the output of `dotnet list PasswordManager.slnx package --include-transitive`.
