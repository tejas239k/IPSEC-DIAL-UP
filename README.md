# IPSEC-DIAL-UP
Here I have configured the ipsec dial up vpn in the fortigate firewall for both the local users and the LDAP users as well. For local user we need to configure the ikev2 and enabling the eap protocol and for LDAP users we need to configure the ikev1 as LDAP and IKEv2 are not compatible with simple IKEv2 we need to configure EAP-TTLS or EAP-MSCHAPv2 (with LDAPS/NPS/RADIUS)
