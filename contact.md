---
layout: page
title: "Contact"
description: "Editorial correspondence, corrections, and technical inquiries for Inside Dev."
permalink: /contact/
---

Inside Dev welcomes factual corrections, primary source tips, and technical documentation from researchers, engineers, and policy analysts.

## Editorial Address Status

{% if site.data.site.contact.status == "placeholder" %}
A dedicated production mailbox for `{{ site.data.site.domain }}` is currently being provisioned. Until an active address is published here, the site configuration holds the placeholder identifier `{{ site.data.site.contact.address_placeholder }}`.

Site administrators can set the final editorial contact address in `_data/site.json` without editing templates.
{% else %}
Direct editorial inquiries and correction requests to `{{ site.data.site.contact.address_placeholder }}`.
{% endif %}

## Submitting Corrections

When reporting an error in a published newsletter issue, include the issue URL, the specific statement in question, and a link to primary documentation (such as an official advisory, regulatory filing, or peer-reviewed paper). Verified corrections are appended with an explicit update date in the article header.
