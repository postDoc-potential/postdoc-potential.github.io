# HOW TO USE THIS TEMPLATE
#
# 1. Copy this file into the `webinar/` folder of the site repo and rename it,
#    e.g. `webinar/s01e04.md`.
# 2. Delete these instruction comments (everything above the `---` front
#    matter fence below) before publishing.
# 3. Fill in the 5 things that change episode to episode — marked ">>> EDIT"
#    below. Everything else (page chrome, section headings, "Guest Speaker" /
#    "About Speaker" / "Hosts" labels, footer) comes from the shared layout
#    (_layouts/feature.html) and never needs to be touched here.
# 4. "Main body" = everything below the second `---` fence — write it in
#    plain Markdown, exactly as you already do (headings, bullet lists,
#    links all work).
#
# Delete this whole comment block, then save as webinar/sXXeYY.md.

---
layout: episode

# >>> EDIT 1: episode title & short description
title:  "Next Step After Your PhD? Episode #4"
description: "One-line subtitle / topic for this episode"

permalink: "/webinar/s01e04"
img: "assets/img/webinar/EP_4_Thumbnail.png"

# >>> EDIT 2: YouTube link
# Open the video on YouTube -> Share -> Embed -> copy just the `src="..."`
# URL from the <iframe> code YouTube gives you, and paste it below.
video_embed: "https://www.youtube.com/embed/VIDEO_ID_HERE?si=OPTIONAL_TRACKING_PARAM"

# >>> EDIT 3: speaker name / details / email
speaker:
  name: "Dr Jane Doe"
  pronouns: "She/Her"               # omit the line entirely if not provided
  role_lines:
    - "Assistant Professor"
    - "(Lead, Some Research Lab)"   # add/remove lines as needed
  institution: "Some University"
  linkedin: "https://www.linkedin.com/in/janedoe"   # omit if none
  linkedin_label: "/janedoe"                        # what shows next to the icon
  about: >
    One or two paragraphs about the speaker's background and research.
    Use <br> for a manual line break, or leave a blank line for a new
    paragraph.
  contact_label: "Contact for internship enquiries"   # change wording if needed
  contact_email: "jane.doe@example.edu"               # omit the contact_* lines if no contact ask

# >>> EDIT 5: host names / contact
# This is usually the same list every episode — just copy it from the last
# episode's file unless the team or contacts changed.
hosts:
  - group: "PostDoc Potential"
    note: "(alphabetically)"
    people:
      - name: "Arindam Das"
        link: "https://www.linkedin.com/in/arindam-das-02a882191"
        icon_domain: "linkedin.com"
        icon_label: "arindam-das-02a882191"
      - name: "Dr Aswin Sagar"
        link: "https://www.linkedin.com/in/aswin-sagar-18756b242"
        icon_domain: "linkedin.com"
        icon_label: "aswin-sagar-18756b242"
      - name: "Dr Rituparna Sarkar"
        link: "https://srituparna.github.io/"
        link_label: "srituparna.github.io/"
  - group: "CDWF"
    link: "https://cdwf-clima.github.io/"
    people:
      - name: "Dr. Nabanita Borah"
        link: "https://nabanitaborah.wixsite.com/bohemian"
        link_label: "nabanitaborah.wixsite.com/bohemian"
  - group: "Technical support (Zoom and YouTube streaming)"
    people:
      - name: "Anaajoree"
        link: "https://www.youtube.com/@anaajoree9328"
        icon_domain: "youtube.com"
        link_label: "/@anaajoree9328"
---

<!-- >>> EDIT 4: main body / episode details -->
<!-- Everything below this line is the episode-specific write-up: key
     takeaways, topic lists, resource links, etc. Plain Markdown. -->

In this session, Dr Jane Doe shared her insights on ... The key takeaways are:

- Point one.
- Point two.

##### An optional sub-section

- A resource link, e.g. [Example](https://example.com)