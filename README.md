Windows UserAccountControl and AD Flags Decoder for Splunk

**Download:** [TA-windows_ad_flags_decoder_for_splunk-1.2.0.tgz](https://github.com/zmour/TA-windows_ad_flags_decoder_for_splunk/releases/latest)
==========================================================

Windows security events carry bit masks and hex codes that analysts decode by hand. This add-on decodes them at
search time for the events collected by the Splunk Add-on for Microsoft Windows (sourcetypes WinEventLog and
XmlWinEventLog, classic and XML rendering) and for Active Directory monitoring (sourcetype ActiveDirectory).
Install on search heads. No configuration.

UserAccountControl (4720, 4738, 4741, 4742; admon userAccountControl)
- uac_new_flags, uac_old_flags: every flag set, by name (ACCOUNTDISABLE, DONT_REQ_PREAUTH, PASSWD_NOTREQD...).
- uac_flags_added, uac_flags_removed: what the change did.
- uac_risky_change=true and uac_risky_flags_added when one of these is added: DONT_REQ_PREAUTH (AS-REP roasting),
  PASSWD_NOTREQD, TRUSTED_FOR_DELEGATION, TRUSTED_TO_AUTH_FOR_DELEGATION, DONT_EXPIRE_PASSWORD, USE_DES_KEY_ONLY,
  ENCRYPTED_TEXT_PWD_ALLOWED.
- ActiveDirectory: uac_flags and uac_risky_flags.

Kerberos (4768, 4769, 4771)
- ticket_options_flags: forwardable, renewable, canonicalize, constrained-delegation...
- ticket_encryption_name and weak_encryption=true for RC4 and DES tickets.
- kerberos_result_name and kerberos_result_description (KDC_ERR_PREAUTH_FAILED = wrong password...).

Logons (4624, 4625, 4776)
- logon_type_name (Interactive, Network, RemoteInteractive...).
- status_description / sub_status_description and failure_category / sub_status_category for NTSTATUS codes
  (0xC000006A wrong password, 0xC0000234 locked out, 0xC0000072 disabled...).

Lookups: windows_uac_flags, windows_kerberos_etypes, windows_kerberos_result_codes, windows_ntstatus_codes,
windows_logon_types. Two detections (disabled): risky UAC changes, RC4 service tickets for many services.
Dashboard: risky account changes, weak tickets, logon failure reasons, logon types, Kerberos failures.

Needs Splunk 9.0 or later (bit_and eval function).

Support: ali.zemour@gmail.com

Release notes
-------------
1.2.0
- New icon and logo.

## License

Apache-2.0. Bundled libraries keep their own license.
