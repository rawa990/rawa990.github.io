# Photo Org Studio closed testing

Share [the tester registration page](https://rawa990.github.io/test/). The homepage also offers APK downloads for direct users. Those downloads do not enroll a tester.

## Website configuration

All Google destinations are in the **TEST LINKS** block in [test/index.html](index.html). Search for each link ID below and change its `href` there if the corresponding destination changes. The current links are filled in. No account keys, email list, backend or JavaScript are needed.

| ID | Destination |
| --- | --- |
| `group` | Public About page of the existing Photo Org Studio Android Testers group |
| `memberships` | Google’s My groups page for membership checks |
| `subscribe` | Optional Google Groups email subscription fallback. Keep its group name in sync with the About page. |
| `opt-in` | Web enrollment link copied from the Alpha track's Testers tab |
| `install` | Google Play app listing for the same package as the opt-in link |

Keep the public group address and both Play links free of account selectors, invitation tokens and session parameters. If changing groups, also update the visible name in the troubleshooting instructions and the group email in Play Console. Retain the existing group while a test is running.

The checkboxes are local reminders. The second reveals the install link only when a visitor reports seeing Google’s enrollment confirmation. Google handles membership and enrollment. No result is sent back to the page. The FAQ directs feedback to the Play listing. The privacy contact comes from the public privacy policy.

## Owner checklist for Google Groups

These are manual settings. Publishing this site changes no permissions. In Google Groups open the existing group, then **Group settings → General**. Review any current conversations before broadening their visibility.

- [ ] Keep the existing group address `photo-org-studio-android-testers@googlegroups.com`. A shorter optional display name is **Photo Org Studio Testers**.
- [ ] Suggested description — Official Google Play closed testing community for the Photo Org Studio Android app. Join to participate in testing, receive testing information and share feedback.
- [ ] Set **Who can search for group** to **Anyone on the web**.
- [ ] Set **Who can join group** to **Anyone on the web** so signed-in testers can join directly without owner invitations or approvals. If policy prevents direct joining, allow requests, review them promptly and explain the delay to testers.
- [ ] Set **Who can view conversations** to **Group members**. Keep the membership list and email addresses restricted to owners or managers. Consider whether old posts contain private details first.
- [ ] Save and open the public About link using a different eligible Google account. Verify a person outside your organization can find **Join group**, join and see the group in **My groups**. Test with a volunteer outside Iraq too.

See [Google Groups permissions](https://support.google.com/groups/answer/2464926?hl=en) and the [community recruitment tutorial](https://www.reddit.com/r/AndroidClosedTesting/comments/1bao1rm).

## Owner checklist for Google Play Console

The website does not change the app, Android configuration or Play Console.

- [ ] In **Test and release → Testing → Closed testing → Alpha**, check that a release is available to testers. A draft or a first release still under review cannot provide access. Check **Publishing overview** for pending changes.
- [ ] In **Testers**, select Google Groups and verify the exact email above. Compare the web opt-in link with `opt-in` and the Android listing with `install`. Confirm private testing feedback is available.
- [ ] Check **Countries/regions** on the closed track. Include all available intended tester countries. Verify the volunteer’s Play country is covered.
- [ ] In the device catalog and app bundle details, check supported devices and exclusions. Review minimum SDK 24 (Android 7.0), CPU architectures and hardware filters. Avoid unnecessary exclusions. Confirm compatibility on a real phone.
- [ ] Have a volunteer outside Iraq use a different, eligible Google account from the owner. Use the same account on the phone, in Groups and on both Play pages. Check for internal-test enrollment if closed testing is unavailable. An internal tester needs to leave the internal test before joining the closed one.
- [ ] Confirm the volunteer can join the group, opt in, see **You are a tester**, install through Google Play, open Studio and send private feedback. If the listing is unavailable, check the active account and use the download link on the confirmed opt-in page. A signed-out request can return 404 while the app is in closed testing.
- [ ] Track Google Play opt-ins on the dashboard. Group membership, website clicks and direct APK installs do not measure enrollment. Recruit at least 12 genuine testers who stay opted in continuously for at least 14 days. Ask them to use the app throughout, keep it installed and provide honest feedback. Record issues, fixes and retest results.
- [ ] Apply for production access separately once eligible. Google reviews engagement, feedback and readiness. Meeting the minimum alone does not guarantee approval.

See [Play testing tracks](https://support.google.com/googleplay/android-developer/answer/9845334?hl=en) and [production access requirements](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en).

## Preview and deploy

1. From the site repository root run `python -m http.server 8080 --bind 127.0.0.1`. Open the homepage on that port and follow its closed test link.
2. Test a narrow phone, a tablet and a desktop. Check the same-account warning, both help panels, all six FAQs, keyboard focus and the privacy link. Confirm the install link stays hidden until the Play checkbox is selected and hides again when cleared.
3. Check each Google destination with an eligible account. Never publish a personal link copied from a signed-in browser.
4. Review `git diff --check` and the staged changes. Commit only the intended site files and push to `main` in `rawa990/rawa990.github.io`. GitHub Pages serves the repository root. No extra build step is needed. Leave `version.json` and the APK files alone for signup changes. Updating the feed triggers the direct-install release workflow.
5. Wait for the Pages deployment to finish. Open the public registration page linked above and recheck the homepage link, icon, stylesheet and enrollment steps on a phone.
