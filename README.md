# ACGPL - No Predatory

Ac’s Common General Public License, Version 1.0 (ACGPL-1.0)

**Discussion draft only.** This [draft](LICENSE) has not undergone legal
review and is not a final release.

ACGPL is an independent, source-available reciprocal license. It is not an
OSI-approved open source license or an FSF-approved free software license.

## What it permits and requires

People and organizations that do not meet the definition of a Predatory
Entity may use the software commercially, modify it, and train AI models on
it under the license. This permission covers the licensed work. It does not
decide whether a particular use is fair use under 17 U.S.C. § 107 or grant
rights in someone else's data.

- **Distribution:** License the covered work as a whole under ACGPL-1.0 and
  provide recipients with the Corresponding Source at no charge.
- **Network use:** If you modify the software and let users interact with it
  remotely, prominently offer those users the Corresponding Source of that
  version at no charge over the network.
- **AI tools:** Section 1 defines Predatory Entities and Predatory Tools by
  conduct and control. The names are illustrative, not a separate blocklist.
  Even otherwise eligible developers may not process the work with those
  tools, including through intermediaries or with zero data retention.
  Section 5 reserves text and data mining rights against those entities and
  tools.

## How it differs from GNU AGPLv3

Both licenses address distribution and remote interaction with modified
software. ACGPL adds eligibility and tool restrictions through its own
terms. It does not incorporate GNU AGPLv3 or amend it. Do not attach these
restrictions to AGPLv3 code or assume the two licenses are compatible.

## Applying this draft to a project

1. Confirm you have authority to license the code and that all third-party
   obligations can be met. Preserve existing copyright notices.
2. Copy [LICENSE](LICENSE) unchanged to the project root. Identify the covered
   files and the copyright holders in your project documentation.
3. Add the following line in the appropriate comment syntax to covered files:

   ```text
   SPDX-License-Identifier: LicenseRef-ACGPL-1.0
   ```

   This is a custom SPDX reference, not an SPDX License List entry. When
   preparing an SPDX document, associate the reference with the full text.
4. Provide source downloads for recipients and, where Section 3(b) applies,
   link the source offer prominently in the running service.
