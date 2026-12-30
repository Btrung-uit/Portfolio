---
name: Bảo Trung Portfolio
description: A project-led portfolio for .NET full-stack internships.
colors:
  plum: "#101b28"
  paper: "#f3f1ec"
  soft: "#172637"
  muted: "#b0bfce"
  on-plum: "#f0f3f8"
  on-plum-muted: "#b0bfce"
  accent: "#b9ef94"
  line: "#3b4c60"
  plum-line: "#3b4c60"
  focus: "#b9ef94"
typography:
  display:
    fontFamily: "Bricolage, system-ui, sans-serif"
    fontWeight: 750
    lineHeight: 1.04
    letterSpacing: "-0.028em"
  body:
    fontFamily: "system-ui, sans-serif"
    fontSize: "1rem"
    lineHeight: 1.6
rounded:
  action: "0.5rem"
  image: "0.75rem"
  feature: "1rem"
components:
  primary-action:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.plum}"
    rounded: "{rounded.action}"
    padding: "0.7rem 1.125rem"
  featured-project:
    backgroundColor: "{colors.soft}"
    textColor: "{colors.on-plum}"
    rounded: "{rounded.feature}"
---

## Overview

The portfolio is an editorial project showcase. The name, portrait and visible TeamPulse preview introduce the developer and his work. Project screenshots and contribution links support the hiring decision.

## Colors

Deep navy anchors the introduction, projects and contact. Slate separates the flagship project. Warm paper holds the biography. Light green identifies actions and emphasis on navy.

## Typography

Use the self-hosted Bricolage Grotesque for headings, including names with Vietnamese diacritics. Use system type for copy and controls.

## Layout

The content column caps at 74rem. The hero includes a compact TeamPulse preview. The flagship case study provides a screenshot and expanded pull request evidence. Hotel Booking leads the supporting two-column case studies beside EasyToDoList; all stack on mobile.

## Components

Use filled buttons for the main action and underlined links for source, release, and demo links. Caption product screenshots when they show sample data. Preserve keyboard focus on all links and the native disclosure.
