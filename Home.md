# Hikvision ISAPI SDK Wiki

**English** · [简体中文](Home-zh-CN)

This Wiki documents `@lystudio/hikvision-isapi`, a Node.js 16.20.2+ SDK for direct ISAPI access to Hikvision access control devices. It uses JavaScript ES Modules and includes TypeScript declarations. Development tools and the web console use Node.js 22+; see [compatibility](Compatibility).

## Start here

1. Install the SDK with `npm install @lystudio/hikvision-isapi`. For source builds, see the [development guide](Development).
2. [Configure a client](Configuration) with the device origin and credentials.
3. Read device capabilities and try read-only operations in the [web console](Web-Console).
4. Use the resource guides for your application.

## Guides

- [Client configuration](Configuration)
- [API reference](API-Reference)
- [Batch operations](Batch-Operations)
- [Face enrollment](Faces)
- [Events and images](Events-and-Images)
- [Device time and NTP](Device-Time)
- [Web test console](Web-Console)
- [Development and contributing](Development)

## Conventions

Examples use an existing `client` unless they show its creation. Replace sample dates, IDs, image URLs, and server addresses with your own test values. Mutating examples change device state when run.

Identifiers such as employee numbers and card numbers are strings. Device fields are retained rather than normalized into a model that discards vendor data. Support depends on the device model and firmware; mock tests do not certify device compatibility.

The SDK does not establish network connectivity to private devices or manufacture missing event images. See [events and images](Events-and-Images) and [error handling](API-Reference#errors-and-retries).
