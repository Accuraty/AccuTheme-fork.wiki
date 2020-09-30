# How do I add on-brand fonts to the project and get Boostrap to use some of them?

## Quick Overview

_This covers hooking up only TypeKit, Adobe Fonts._

In brief we use DNN skin objects (usually in _preheader.ascx) to tell DNN's page build to get the CSS item on the page and then just wire things up in to Bootstrap in src/styles/theme/_variables.scss in the Typography section.

Temporary example of a simple Intranet with on-brand fonts defined in Adobe Fonts (TypeKit).

Get the TypeKit CSS "on the page"

[{theme}/includes/_preheader.ascx](https://github.com/Accuraty/CHRC-AppMgmt2020/blob/44764d1fd3ba6d02a62ea10cdf1ef1df16c733f9/app/Portals/_default/Skins/AccuTheme/includes/_preheader.ascx#L43)

Brand-define the fonts for self-documentation and get them used everywhere by Bootstrap, in this case we are setting Lato as the used-everywhere sans-serif font and then also added roboto-monospace for any pre/code needs

[src/styles/theme/_variables.scss](https://github.com/Accuraty/CHRC-AppMgmt2020/blob/44764d1fd3ba6d02a62ea10cdf1ef1df16c733f9/app/Portals/_default/Skins/AccuTheme/includes/_preheader.ascx#L43)