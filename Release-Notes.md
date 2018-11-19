This is only for simple release notes.
# 1.3.8
- **Bugfix** Routes were not behaving properly in the picnictable due to the language
- **Bugfix** Glitch with article tags showing over the overlay
- **New** Translation in French is complete (no more will be done, JP is there, but at a minimum)
- **Updated** Appveyor build is now fully automated

# 1.3.0
## Summary
- **Bugfix** Fix template to works in IE 11+ (Not tested with older)
- **Bugfix** Fix routing with params (It had strange behavior)
- **Updated** The picnic styles
- **Updated** The nupkg does not contains anymore the `package-lock.json`
- **New** Added a new `site.scss` for personal site config (not picnic)
- **New** A 404 page is now displayed when the URI is wrong
- **New** Eslint (`npm run lint` for manual execution. Not automated with WebPack)
- **New** New template **vuejs-picnic-table**
    - Vee-Validate: For forms validation
    - Vue-i18n: For internationalization
    - [More details in the wiki](https://github.com/Nordes/HoNoSoFt.DotNet.Web.Spa.ProjectTemplates/wiki)

# 1.2.0 
Full details at: [Milestore 1.2.0](https://github.com/Nordes/HoNoSoFt.DotNet.Web.Spa.ProjectTemplates/issues?utf8=%E2%9C%93&q=is%3Aissue+milestone%3A1.2.0+)

## Summary
- Readme (Update the badges, text, stats)
- AppVeyor automatic build + deployment unlocked in order to easy publish
- Add a paging example in the Weather demo page
- Performance
    - Kestrel is now configured for GZip compression

# <= 1.1.0
Not really covered ;) 