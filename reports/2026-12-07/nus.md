# National University of Singapore (NUS) · usability audit · 2026-12-07

Pages read: home https://www.nus.edu.sg/ (ok, HTTP 200, 1957 ms, 78 KB) ·
admissions https://www.nus.edu.sg/admissions (bot_check_page, HTTP 200, 266 ms, 0 KB)
robots.txt: none found (HTTP 404), so no rules apply.

## Heuristics

| # | Heuristic | Severity | Evidence from the HTML |
|---|---|---|---|
| 1 | Visibility of system status | 1 | `home:title` = "NUS - National University of Singapore"; `home:breadcrumbs.present` = true; `home:navigation.aria_current_count` = 0 (the menu does not mark the section you are in); `home:http.response_ms` = 1957 (one measurement; slower than the other sites) |
| 2 | Match between system and the real world | 1 | `home:navigation.landmarks.0.top_level_links` = ["Home", "Admissions", "Education", "Research", "Sustainability", "News", "Giving", "About"] (plain words); `home:headings.h2` = "Sidebar" (a heading that names a layout part, not content) |
| 3 | User control and freedom | 1 | `home:navigation.home_links` = 16; `home:breadcrumbs.present` = true; `home:autoplay_media` = 0; `home:carousel_or_slider_hints` = 9 (sliders are present; whether they move on their own and can be paused needs a human check) |
| 4 | Consistency and standards | 3 | `home:headings.h1_count` = 0; `home:lang` = null (the page does not declare its language); `home:landmarks.main` = false; `home:links.empty_text` = 25; `home:images.missing_alt` = 3; the admissions page could not be compared (`admissions:outcome` = "bot_check_page") |
| 5 | Error prevention | 1 | `home:forms.inputs` = 1; `home:forms.inputs_without_label` = 1; `home:forms.unlabelled_with_placeholder_only` = 1 (the only text field, most likely the search box, has a placeholder but no label) |
| 6 | Recognition rather than recall | 1 | `home:navigation.landmarks.0.top_level_link_count` = 8; `home:links.vague_text_total` = 3; `home:links.vague_text_by_phrase.learn more` = 3; `home:search.search_input` = true |
| 7 | Flexibility and efficiency of use | 2 | `home:meta_viewport` = "width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" (stops phone users from zooming in); `home:skip_link.present` = false; `home:navigation.landmarks.0.links` = 80; `home:search.search_form` = true |
| 8 | Aesthetic and minimalist design | not judged | not judged from HTML: the layout cannot be seen. A human should look at the sliders (`home:carousel_or_slider_hints` = 9) and the cookie notice (`home:cookie_banner_hints` = "mentions consent or cookies") |
| 9 | Help users recognise, diagnose and recover from errors | not judged | not judged from HTML: the page shows no error state; `home:forms.forms` = 2 |
| 10 | Help and documentation | 1 | `home:help_faq_contact_links` = "Contact us"; `home:footer_contact.phone_pattern` = true; `home:footer_contact.postal_address_pattern` = true; no FAQ or help link was found on the home page |

Severity: 0 no problem, 1 cosmetic, 2 minor, 3 major, 4 severe (see HEURISTICS.md). Lower is better.

## Three suggestions for the web team
1. **Links and images on the home page · Consistency and standards.** 25 links have no text and 3 images
   have no alt attribute (`links.empty_text` = 25, `images.missing_alt` = 3). Give each icon link an
   accessible name (visible text or `aria-label`) and each image an alt text, so screen-reader users know
   where a link goes.
2. **The viewport setting in the page head · Flexibility and efficiency of use.** The page sets
   `maximum-scale=1.0, user-scalable=no`, which stops visitors from zooming in on a phone. Remove these two
   values so people with low vision can enlarge the text.
3. **The page language and main heading · Consistency and standards.** The `<html>` element has no `lang`
   attribute and the page has no `<h1>`. Add `lang="en"` and one main heading, and wrap the content in a
   `<main>` element, so screen readers pronounce the page correctly and can jump to its content.

## Since last week
The home page answered with its content for the first time (`home:outcome` = "ok", last week "bot_check_page"),
so eight heuristics could be judged from it: total severity 11, highest 3 (Consistency and standards). The
admissions page still answered with a bot-check page (`admissions:outcome` = "bot_check_page"), now the empty
212-byte check page again (`admissions:http.bytes` = 212, last week 953). robots.txt now answers HTTP 404
(`home:robots.status` = 404) instead of an HTML page; either way no rules apply. Because only one page was read,
these scores may change once the admissions page can be read too.

## Limits
Judged from the HTML of two pages only. Visual design, colour contrast and real tasks were not judged.
These findings are prompts for a human evaluator, not verdicts.
