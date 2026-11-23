# How we differ from GrapheneOS on security

Tantal is an independent project based on GrapheneOS. The firmware is
still in development. This page describes the expected security
trade-offs and the optional features under consideration.

## Update delay

Tantal releases will follow GrapheneOS releases. The delay leaves a
window in which Tantal users are still waiting for a fix already
available in GrapheneOS. There is no promised release deadline.

## No security preview channel

Embargoed patches from the GrapheneOS security preview channel become
available to Tantal when the sources are published.

## microG

The proposed integration would let users enable signature spoofing for
microG. Apps that rely on Google Play services checks may have weaker
protection with microG. The proposal leaves microG off by default.

## Titanium

Titanium is being considered as an optional browser with extension
support. An extension with access to all sites can see what you do on
those sites. Titanium updates depend on a third-party developer.

## Our privileged components

Decisions about privileged components and platform changes will be
documented in the [decision log](/decisions/).
