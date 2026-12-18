# CloudKitchens · Market Match Finder

Interactive on-site tool for CloudKitchens. A restaurant operator picks concept, audience, budget and reach, gets a shortlist of CloudKitchens markets on a map, and unlocks a per market brief after entering contact details.

## Deploy

Static site, no build. The tool is `index.html` at the root, served as the home page.

## Embed on the site

```html
<iframe
  src="DEPLOY_URL/"
  title="CloudKitchens Market Match Finder"
  loading="lazy"
  style="width:100%;border:0;min-height:1400px"
  referrerpolicy="no-referrer">
</iframe>
```

## Lead capture

The unlock block is where the HubSpot form goes in production. The form submit is what creates the lead and releases the market brief, so value comes first and the signup follows.
