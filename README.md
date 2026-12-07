# Circuit League product guide

GitHub Pages serves the static files at the root of the master branch. Keep the noindex directive. Serve this directory over HTTP to preview the guide.

## Coverage and source map

The guide tracks Pickleball-Tournaments `origin/main` at `3389ddfa0cf7cb34a0629e97233a8fc0b9bce0a2` on December 6, 2026. It includes Match set wording, direct booking and result actions, the city-to-setup handoff, and tournament-day scheduling. Installed-version availability and provider delivery are awaiting release verification. Local checks cover the iPhone app and browser at 402 × 874 in dark mode with default text and 100% browser zoom. Earlier screenshots retain their original app revisions below. The installed release can differ from the guide’s source revision.

The four changes in that revision affect [sign-in links](index.html#setup-sign-in), [ended teams](index.html#profile-league), [challenge reminders](index.html#challenge-reminders) and [profile photos](index.html#profile-photo-recovery). The iPhone returned to private League settings from a local sign-in email. The ended-team component and challenge reminder database regressions passed. The iPhone picker reached its review state against a local upload fixture. The real Storage rerun and installed release remain unverified.

The route column covers the player screens under apps/mobile/src/app/{(tabs)/league,league}. Home and Profile provide shared entry points. On web, apps/web/src/app/league-handoff-paths.ts defines member destinations, public-routes.tsx owns invite, help, marketing and recap unsubscribe, and ops-routes.tsx owns the private console.

The December 5 local browser check exercised all 30 registered member handoff paths, six contextual URLs and four invalid-link recoveries in dark mode at 402 × 874. It checked the app destinations and confirmed that the browser made no member REST reads. Several routes were also opened in the iOS simulator. On December 6, the public host returned rendered not-found pages for all 30 member handoff routes and for the checked League information, invitation, rules and unsubscribe entries. The [release status](index.html#web-release-status) records the public availability and in-app alternatives.

| Guide chapter | Native route suffixes or adjacent surface | Implementation owners |
| --- | --- | --- |
| [Join Circuit League](index.html#setup) | setup, index | LeagueSetupScreen, LeagueMemberHome, LeagueStoreAgeRecheck |
| [Invite or follow someone](index.html#friends) | friends, join/[code] | LeagueFriendsScreen, LeagueFlyerActions, LeagueInviteLinkScreen |
| [Set your searches and times](index.html#matchmaking) | matchmaking, times, widening/[offerId] | LeagueSearchCriteria, LeagueTimesEditor, LeaguePauseSheet, LeagueWideningScreen |
| [Play with a regular partner](index.html#teams) | teams/new, teams/[teamId], teams/invites/[inviteId] | LeagueTeamScreen, LeagueTeamInviteResponseScreen |
| [Answer a match offer](index.html#offers) | proposals/[proposalId] | LeagueProposalScreen, LeagueNeedsYouSection, LeagueOpenSpotShare |
| [Arrange a challenge or rematch](index.html#challenges) | challenges/index, challenges/new, challenges/[challengeId] | LeagueChallengeComposerScreen, challengeActions, LeagueChallengeDetail, 108-league-challenges.sql |
| [Start a match at the courts](index.html#scan) | scan/index, scan/join, scan/sessions/[sessionId], my-code | LeagueMyCodeScreen, LeagueScanPlanForm, LeagueScanJoinScreen, LeagueScanSessionScreen |
| [Find your booking and coordinate](index.html#play) | matches/index, matches/[matchId], chat/[threadId] | LeagueMatchScreen, LeagueMatchCalendar, LeagueChatScreen, LeagueCheckInConsent |
| [Cancel or report that nobody played](index.html#cancel) | Match detail and conduct | LeagueMatchCancellation, LeagueMatchCallOff, LeagueMatchAbsence |
| [Report, review or correct scores](index.html#scores) | matches/[matchId]/report | LeagueScoreEditor, LeagueScoreReportScreen, LeagueResultProblemEntry, LeagueResultCorrection |
| [Read standings and player records](index.html#boards) | boards, players/[competitorKey], recaps/[snapshotId] | LeagueBoardPlacePicker, LeagueBoardsScreen, LeagueSeasonProgress, LeagueStatsScreen, LeagueRecapArchive |
| [Choose a venue or suggest a court](index.html#venues) | venues, venues/[venueId] | LeagueVenueScreen, LeagueVenuePopularTimes, SuggestLeagueVenueSheet |
| [Manage alerts, account and privacy](index.html#notifications) | settings, notifications | LeagueNotificationPreferences, LeaguePlaySettings, LeagueResetCodeRow |
| [Block, report or answer a conduct case](index.html#safety) | blocks, conduct/index, conduct/[caseId] | LeaguePlayerBlockSheet, LeagueConductScreen, ConductSupportEmail |
| [Run the League console](index.html#ops) | Operator web console | LeagueOperationsPage, QueueWorkspace, OperationsTools, LeagueParticipation |
| [Where League is available](index.html#launch) | Web marketing, invite and handoff | public-routes.tsx, league-handoff-paths.ts, circuit-league-release-manifest.md |

Shared and server rule cross-checks use packages/shared/src/league, supabase/schemas/30_functions, the Circuit League decisions (including rating, participation, season progress and editorial recap) and apps/docs/docs/operations/circuit-league-reference.md. For rule changes, compare the affected screen and canonical SQL with the latest decision.

## Walkthrough images

The published walkthrough links open 16 chapter overviews and 12 exact screenshots. The guide stores 22 linked examples locally. Eight inline images come from the isolated app on an iPhone 17 Pro simulator with dark mode and default text. The operator queue image comes from dark Chrome at 402 × 874 and 100% zoom. Refresh a screenshot when the relevant workflow changes.

- images/setup.webp — dark iPhone 17 Pro capture of the membership-ready receipt after deferring venues and times on app source a952563dab0581d696b6d77009506b64985e65ac, encoded from owned-ios-newcomer-joined-deferred.png with SHA-256 `47602c137c7dca8687492dc046513d27d4d483367f984f686add05aa06f3f560`
- images/matchmaking.webp — dark iPhone 17 Pro capture of an active men’s singles search with next-week hours on app source `40a629bf542009a91583fc7c351a1b11f184fae8`, encoded from owned-ios-next-week-search-current.png with SHA-256 `b435a936a50300418264ca6091e4d430421136525bd4ff62f0e1a78c7b14f51f`
- images/offers.webp — dark iPhone 17 Pro capture of a prepared fictional offer on app source a952563dab0581d696b6d77009506b64985e65ac, encoded from owned-ios-matchmaking-offer-before-hold.png as WebP with SHA-256 `0710e0222197278ceaa83a703fd23e368124ee0f98aa0d95a70368b9107ad27e`
- images/booked-match.webp — dark iPhone 17 Pro capture of Match set, Pacific date details and the three booking actions at `8eb591df194de19968a3d98c76f733c7252bccea`, encoded from owned-ios-current-booked-match-actions.png with SHA-256 `ad73cabafd1ae62b4519b7bea00b21ec447e017cf34f40d8291e33d8ee885e33`
- images/challenge-time.webp — dark iPhone 17 Pro capture of the recipient’s challenge time confirmation on app source a952563dab0581d696b6d77009506b64985e65ac, encoded from owned-ios-challenge-time-confirm.png as WebP with SHA-256 `75cfb9343a1865f105242a28ff93f8d7cc49792064cde191a920273c32743221`
- images/scan-ready.webp — dark iPhone 17 Pro capture of a fictional singles Scan plan ready to start on app source a952563dab0581d696b6d77009506b64985e65ac, encoded from owned-ios-scan-start-ready.png as WebP with SHA-256 `431d5b27b32382beb880b2fc109413a4986dfd7b091f5fa62c230ff9a270ec47`
- images/scores.webp — dark iPhone 17 Pro capture of Review new score, the deadline and the single-game exclusion action at `89c56e2d91a920a2cedb2489b5213efeff6435e6`, encoded from owned-ios-score-proposal-replacement-deadline.png as WebP with SHA-256 `e3848acb26fbba573db8ca18ee6ee542734bc20555b3d1599bc6f4d8803b0c00`
- images/boards.webp — dark iPhone 17 Pro capture of the frozen Season 1 men’s doubles snapshot with tied ranks on app source a952563dab0581d696b6d77009506b64985e65ac, encoded from owned-ios-frozen-ranked-board.png with SHA-256 `e6f054673d468c577ba35c17b0729c3c7ad861a9adcdcda67674f623da51c493`
- images/operator-queue.webp — dark Chrome capture of the operator queue and recent viewing mark on a fictional contested conduct case, encoded from owned-web-queue-viewing.png with SHA-256 `8c7cf485aac52b80ee6664f5647c1b2f87c15ecd1d22ad499d8f4bc7bd838eae`


### Linked iPhone examples

These images use fictional players and the dark iPhone 17 Pro configuration. The guide links to each image from the relevant walkthrough examples.

- `images/call-off-waiting.webp` shows the requester waiting for the other player’s answer. Source capture is `owned-ios-call-off-before-lapse.png`.
- `images/team-search-after-cancellation.webp` shows the partner’s **Search again** option after a fixed-doubles cancellation. Source capture is `owned-ios-fixed-cancel-partner-restart.png`.
- `images/propose-a-score.webp` shows a retained proposed score after refreshing the original. Source capture is `owned-ios-proposed-score-draft-retained.png`.
- `images/venue-activity.webp` shows a reached singles target and a separate Popular times empty state. Source capture is `venue-singles-target-reached.png`.
- `images/widening-time-next-week.webp` shows a single-week suggestion before it is accepted. Source capture is `owned-ios-widening-time-ready.png`.
- `images/suggested-time-every-week.webp` shows the recurring save buttons returned for a compatible start on the next week's schedule. Source capture is `owned-ios-suggested-time-every-week.png` at `89c56e2d91a920a2cedb2489b5213efeff6435e6`. SHA-256 is `87203c18bc71329b23ee06ded001c52115e59c821f1f64a1f505adefc09bc9c9`.
- `images/popular-time-selected.webp` shows a shaded Friday hour selected in **Popular at your venues**. Source capture is `owned-ios-popular-time-selected.png` at `89c56e2d91a920a2cedb2489b5213efeff6435e6`. SHA-256 is `15a3469a8e057a47c67459a79c6614bf68d753c989e23cb8d6ff4cba97ab4d26`.
- `images/popular-time-prefilled.webp` shows the Friday editor with 3–5 PM prefilled and the week-scope choices. Source capture is `owned-ios-popular-time-prefilled.png` at `89c56e2d91a920a2cedb2489b5213efeff6435e6`. SHA-256 is `b182b6d171a27d7c8854b7624c98c7a76cdea19b310729e06d9b44b4f797f149`.
- `images/team-shared-availability.webp` shows overlapping hours and a shared court. Source capture is `owned-ios-team-overlap-partner-resumed.png`.
- `images/home-match-set.webp` shows a booked League match on Home, with its time zone. Source capture is `owned-ios-current-home-match-set.png`.
- `images/challenge-confirm-time.webp` shows a full team challenge with the choice to confirm or suggest another time. Source capture is `owned-ios-fixed-challenge-reminder-latest-time.png`.
- `images/scan-rotating-lineup.webp` shows the starting rotation editor for four players. Source capture is `owned-ios-scan-rotating-edit.png`.
- `images/recap-archive.webp` shows two ready weekly recaps. Source capture is `owned-ios-weekly-recap-archive.png`.
- `images/board-499-places.webp` and `images/board-500-places.webp` show the same fictional player and place on either side of the display cutoff. Source captures are `owned-ios-board-499-exact-rank.png` and `owned-ios-board-500-percentile.png` at `89c56e2d91a920a2cedb2489b5213efeff6435e6`. SHA-256 values are `39e6591f893a66657952649643751a80bae04a3fcb23346546d05504b69feabf` and `c85bd1db76a7c2d479580b62f772905b5a18b7e99efbd96640211ab68851786b`.
- `images/challenge-reminder.webp` shows a challenge reminder in Notifications. Source capture is `owned-ios-fixed-challenge-reminder-inbox.png`.
- `images/league-notification-reminder.webp` shows the League reminder and its Turn on and Not now actions. Source capture is `owned-ios-weekly-notification-reminder.png`.
- `images/invite-your-regulars.webp` shows Bring your regulars and the Invite friends action in Friends. Source capture is `owned-ios-bring-your-regulars-current.png`.
- `images/team-challenge-waiting.webp` shows which two players still need to answer a named team challenge. Source capture is `owned-ios-team-challenge-waiting-current.png`.
- `images/rotating-score-review.webp` shows the current opponent review and the two response buttons. Source capture is `owned-ios-rotating-review-current-outline.png`.
- `images/final-score-correction.webp` shows a selected game and a correction draft before submission. Source capture is `owned-ios-final-correction-draft-current.png`.
- `images/scan-review-full-plan.webp` shows a full Mixed Scan plan that still needs a lineup review. Source capture is `owned-ios-scan-mixed-review-lineup.png`.
