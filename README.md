### whoami

As a [cybersecurity researcher](https://www.dsinternals.com/en/projects/#active-directory-andentraid-security-research) at SpecterOps and open-source developer, I am all about Active Directory, Entra ID, Passkeys, and PowerShell.
I typically publish my findings to [my blog](https://www.dsinternals.com/en).
My flagship projects are the [DSInternals PowerShell module](https://github.com/MichaelGrafnetter/DSInternals) and [Active Directory Firewall](https://github.com/MichaelGrafnetter/active-directory-firewall). 

#### Windows Tools

- 🛡️[Active Directory Firewall](https://github.com/MichaelGrafnetter/active-directory-firewall) - Host-based firewall hardening for domain controllers, deployed through Group Policy, including RPC filters.
- 🪪[DSInternals SID Extension View](https://github.com/MichaelGrafnetter/sid-extension-view) - Displays the SID extension in the Windows certificate viewer.

#### PowerShell Modules

- 📑[DSInternals](https://www.powershellgallery.com/packages/DSInternals) - Active Directory password auditing, ntds.dit database file manipulation, and much more.
  ([source](https://github.com/MichaelGrafnetter/DSInternals))
- 🔐[DSInternals.Passkeys](https://www.powershellgallery.com/packages/DSInternals.Passkeys) - Administrative registration of passkeys in Microsoft Entra ID and Okta.
  ([source](https://github.com/MichaelGrafnetter/webauthn-interop))
- 🛡️[DSInternals.RpcFilters](https://www.powershellgallery.com/packages/DSInternals.RpcFilters) - Management of RPC filters in the Windows Filtering Platform (WFP).
  ([source](https://github.com/MichaelGrafnetter/RPCFilterManager))

#### .NET Libraries and NuGet Packages

Functionality exposed in my PowerShell modules is also available through these NuGet packages, aimed at .NET developers:

- 📑[DSInternals.Replication](https://www.nuget.org/packages/DSInternals.Replication)
- 📑[DSInternals.DataStore](https://www.nuget.org/packages/DSInternals.DataStore)
- 📑[DSInternals.SAM](https://www.nuget.org/packages/DSInternals.SAM)
- 📑[DSInternals.Common](https://www.nuget.org/packages/DSInternals.Common)
- 🛡️[DSInternals.Win32.RpcFilters](https://www.nuget.org/packages/DSInternals.Win32.RpcFilters)
- 🔐[DSInternals.Win32.WebAuthn](https://www.nuget.org/packages/DSInternals.Win32.WebAuthn)
- 🔐[DSInternals.Win32.WebAuthn.Adapter](https://www.nuget.org/packages/DSInternals.Win32.WebAuthn.Adapter)
- 🪪[HID.Crescendo.SDK](https://www.nuget.org/packages/HID.Crescendo.SDK) - Unofficial packaging of the HID Crescendo SDK for smart cards and security keys.
  ([source](https://github.com/MichaelGrafnetter/hid-crescendo-sdk))

#### Group Policy ADMX Templates

- 📜[Microsoft Defender Attack Surface Reduction (ASR)](https://github.com/MichaelGrafnetter/defender-asr-admx)
- 📜[YubiKey Smart Card Minidriver](https://github.com/MichaelGrafnetter/yubikey-minidriver-admx)
- ~~📜[YubiKey PIV Manager](https://github.com/MichaelGrafnetter/yubikey-piv-manager-admx)~~ (archived)

#### Security Research and BloodHound

- 🔐[Pass-the-Passkey Family of Attacks](https://github.com/SpecterOps/pass-the-passkey) - Black Hat USA 2026 briefing ([write-up](https://specterops.io/passkeys)).
- 🔎[OpenHound-Okta](https://github.com/SpecterOps/openhound-okta) - Okta Collector for BloodHound OpenGraph.
- ~~🔎[OktaHound](https://github.com/SpecterOps/OktaHound)~~ - Legacy Okta Collector for BloodHound OpenGraph.
- 🔎[EntraAuthPolicyHound](https://github.com/MichaelGrafnetter/EntraAuthPolicyHound) - BloodHound OpenGraph collector for Entra ID authentication policies.

#### Just for Fun

- 🌍[Send Spike](https://spike.dsinternals.com/) - Recreation of the iconic, totally realistic computer hacking scene from the film GoldenEye. ([source](https://github.com/MichaelGrafnetter/send-spike))
