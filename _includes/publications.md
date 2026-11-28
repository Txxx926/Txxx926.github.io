<section class="content-section publications" id="publications" aria-labelledby="publications-title">
  <div class="section-heading">
    <h2 id="publications-title">Publications</h2>
    <div class="publication-filter" role="group" aria-label="Filter publications" hidden>
      <button type="button" data-filter="all" aria-pressed="true">All</button>
      <button type="button" data-filter="selected" aria-pressed="false">Selected</button>
    </div>
    {% if site.google_scholar %}<a class="section-link" href="{{ site.google_scholar }}">Google Scholar <svg class="external-arrow" viewBox="0 0 20 20" aria-hidden="true" fill="none" stroke="currentColor" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round"><path d="M5 15 15 5M6 5h9v9"/></svg></a>{% endif %}
  </div>
  {% assign preprint_years = site.data.publications.main | where: 'preprint', true | group_by: 'year' | sort: 'name' | reverse %}
  {% assign conference_papers = site.data.publications.main | where_exp: 'paper', 'paper.preprint != true' %}
  {% assign first_author_years = conference_papers | where: 'first_author', true | group_by: 'year' | sort: 'name' | reverse %}
  {% assign coauthor_years = conference_papers | where_exp: 'paper', 'paper.first_author != true' | group_by: 'year' | sort: 'name' | reverse %}
  {% if preprint_years.size > 0 %}
    <details class="publication-details" open>
      <summary class="publication-group">
        <span>Preprints <span class="publication-count"></span></span>
        <svg class="group-chevron" viewBox="0 0 20 20" aria-hidden="true" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m5 7 5 5 5-5"/></svg>
      </summary>
    <ol class="paper-list">
      {% for year in preprint_years %}
        {% for paper in year.items %}
          {% include publication-entry.html paper=paper %}
        {% endfor %}
      {% endfor %}
    </ol>
    </details>
  {% endif %}
  {% if conference_papers.size > 0 %}
    <details class="publication-details" open>
      <summary class="publication-group">
        <span>Conferences &amp; Workshops <span class="publication-count"></span></span>
        <svg class="group-chevron" viewBox="0 0 20 20" aria-hidden="true" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m5 7 5 5 5-5"/></svg>
      </summary>
    <ol class="paper-list">
      {% for year in first_author_years %}
        {% for paper in year.items %}
          {% include publication-entry.html paper=paper %}
        {% endfor %}
      {% endfor %}
      {% for year in coauthor_years %}
        {% for paper in year.items %}
          {% include publication-entry.html paper=paper %}
        {% endfor %}
      {% endfor %}
    </ol>
    </details>
  {% endif %}
</section>
