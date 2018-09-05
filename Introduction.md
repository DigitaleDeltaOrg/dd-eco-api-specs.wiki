This document is a proposal for an extension to the Digital Delta API, specifically for parameter-based queries for mainly [ecological measurements](https://github.com/DigitaleDeltaOrg/dd-eco-api-specs/wiki/Ecological-Measurements), as opposed to the time-series focused approach that the original DD API used.

To make filtering easy, the [Filter Syntax](https://github.com/DigitaleDeltaOrg/dd-eco-api-specs/wiki/Implementation-Topics) is developed.
A sample implementation in C# for the Filter Syntax, including NUnit tests, is provided in this repository. See [Contents](https://github.com/DigitaleDeltaOrg/dd-eco-api-specs/wiki/Contents-of-the-Repository).

The document describes the required parts ([Measurement level](https://github.com/DigitaleDeltaOrg/dd-eco-api-specs/wiki/Measurement-level)) and optional (discovery) parts ([Discovery level](https://github.com/DigitaleDeltaOrg/dd-eco-api-specs/wiki/Discovery-level)).

Minimal only contains the definitions needed to retrieve measurements. The user will need to know the exact codes or names of the items to query.

Extended provides definitions to discover information, such as finding the codes for parameters, find the measurement objects belonging to a monitoring network, etc. It is build on top of the [Measurements level](https://github.com/DigitaleDeltaOrg/dd-eco-api-specs/wiki/Measurement-level) specification.
Every end-point in the [Discovery level](https://github.com/DigitaleDeltaOrg/dd-eco-api-specs/wiki/Discovery-level)) specification is optional.

Providers (providers of data via this API) can use the definition to implement their own connector for this specification to allow their customers to be consumers of their data.
Consumers (requesters of data via this API) can use the definition to connect to providers.
The samples given are based on the AquaDesk implementation of this specification.
The [tools](https://github.com/DigitaleDeltaOrg/dd-eco-api-specs/wiki/Tools) section provides information concerning suggested tools for easier using of and building solutions for this specification.

To help testing, the [Contents](https://github.com/DigitaleDeltaOrg/dd-eco-api-specs/wiki/Contents-of-the-Repository) section also provides sample [PostMan](https://www/getpostman.com) Collection 2.1 scripts for sample queries.
To help reading the specification, the [Contents](https://github.com/DigitaleDeltaOrg/dd-eco-api-specs/wiki/Contents-of-the-Repository) section also provides an HTML directory, which contains pre-rendered HTML versions of this specification.