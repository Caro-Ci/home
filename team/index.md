---
title: Team
nav:
  order: 3
  tooltip: About our team
---

# {% include icon.html icon="fa-solid fa-users" %}Team

{% include section.html %}

{% include list.html data="members" component="portrait" filter="role == 'principal-investigator' && !former" %}
{% include list.html data="members" component="portrait" filter="role == 'project-management' && !former" %}
{% include list.html data="members" component="portrait" filter="role == 'postdoc' && !former" %}
{% include list.html data="members" component="portrait" filter="role == 'phd' && !former" %}
{% include list.html data="members" component="portrait" filter="role == 'undergrad' && !former" %}

{% include section.html %}

## Former Members

{% include list.html data="members" component="portrait" filter="former" %}


