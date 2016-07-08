These are features we're looking to implement in future versions of Foundation for Emails.

**Want to get involved?** Check out the issues linked to each item below, or browse the ["Help Wanted"](https://github.com/zurb/foundation-emails/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) tag on our issue tracker.

### SCSS
- New SCSS variable - `$small-font-size` or `$small-font-scale`
- Typography: add styles for:
  - `<blockquote>`
  - `<cite>`
  - `<dl>`
  - `<ul class="no-bullet">`
  - `<code>`
  - `<kbd>`
- Move media queries into each component file and combine media queries on build #519

---

### Inky 

**Overall Plans**
- Adding possibility of extending and creating new elements [30](https://github.com/zurb/inky/pull/30) and [Architecting the Future of Foundation for Emails](http://foundation.zurb.com/forum/posts/39717-architecting-the-future-of-foundation-for-emails)

**Possible community projects**

- Spongy Grid for Inky (npm package) [Spongy Grid](http://webdesign.tutsplus.com/tutorials/creating-a-future-proof-responsive-email-without-media-queries--cms-23919)
- Component: `<button>` variation that uses the bulletproof Outlook approach [#35](https://github.com/zurb/inky/issues/35)
- Component: `<table>` for creating...tablular data
- Some type of `<hr>` component [#46](https://github.com/zurb/inky/pull/46)
- Inky Mailchimp editor integration
- Inky Litmus editor integration
- Inky Campaign Monitor editor integration

---


### Build 
- Inliner: options to remove `class` or `id` attributes [#248](https://github.com/zurb/foundation-emails/issues/248)
- Automated uploading to Email Marketing Vendors (Silverpop, Campaign Monitor, MailChimp etc)
  - No API, essentially using a headless browser and script to click through the UI. Considering this step is usually done a few times and about a 5-10min process, automating it across all emails could really speed things up.
- npm run email my@email.com other@email.com to send test emails directly from local machine.

---


### Completed Roadmap Projects

- ZURB Stack: Litmus integration [#286](https://github.com/zurb/foundation-emails/issues/286)
- Standalone / Browser build [#33](https://github.com/zurb/inky/issues/33)
- [Ruby Inky version](https://github.com/zurb/inky-rb) (and other similar integrations)
- All attributes to passed into HTML [45](https://github.com/zurb/inky/pull/45)
- Source ordering in Inky
- Button: border radius support [#214](https://github.com/zurb/foundation-emails/issues/214)
- Grunt version of Inky - [Grunt Inky on npm](https://www.npmjs.com/package/grunt-inky) via @Miw0
- Perl version of Inky - [Inky Perl](https://github.com/theregister/p5-Inky) via @theregister
- Component: `<spacer>` for vertical spacing [#289](https://github.com/zurb/foundation-emails/issues/289)
- Component: `<wrapper>` to target elements within, add background colors, full width sections
