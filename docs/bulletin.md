---
layout: default
title: 주요 연혁
description: KSI의 연구 공개, 커뮤니티 운영과 Research Hub의 변화를 날짜순으로 보존합니다.
permalink: /bulletin/
extra_js: /assets/js/bulletin-filter.js
---

{% assign bulletin_records = site.data.bulletins %}

<section class="bulletin-hero" aria-labelledby="bulletin-title">
  <div>
    <p class="section-index">KSI History</p>
    <h1 id="bulletin-title">주요 <em>연혁</em></h1>
  </div>
  <p>공동체의 출발과 연구 공개, 운영의 변화를<br>날짜순으로 보존합니다.</p>
  <dl aria-label="KSI 연혁 요약">
    <div><dt>기록</dt><dd>{{ bulletin_records | size }}</dd></div>
    <div><dt>첫 기록</dt><dd>{{ bulletin_records.last.date_label }}</dd></div>
    <div><dt>최근 갱신</dt><dd>{{ bulletin_records.first.date_label }}</dd></div>
  </dl>
</section>

<section class="bulletin-ledger" aria-labelledby="bulletin-ledger-title">
  <header class="bulletin-ledger-heading">
    <div>
      <p class="section-index">Milestones</p>
      <h2 id="bulletin-ledger-title">전체 기록</h2>
    </div>
    <p>연구 공개일은 Zenodo 공개본을, 허브 변경일은 GitHub 배포 기록을 기준으로 정리했습니다.</p>
  </header>

  <div class="bulletin-filters" role="group" aria-label="연혁 분류">
    <button class="active" type="button" data-bulletin-filter="all" aria-pressed="true">전체</button>
    <button type="button" data-bulletin-filter="release" aria-pressed="false">연구 공개</button>
    <button type="button" data-bulletin-filter="community" aria-pressed="false">커뮤니티</button>
    <button type="button" data-bulletin-filter="hub" aria-pressed="false">허브·운영</button>
  </div>

  <div class="bulletin-records">
    {% for item in bulletin_records %}
    {% assign bulletin_group = item.category %}
    {% if item.category == 'research-history' %}{% assign bulletin_group = 'release' %}{% endif %}
    {% if item.category == 'design' or item.category == 'infrastructure' or item.category == 'operation' %}{% assign bulletin_group = 'hub' %}{% endif %}
    <article class="bulletin-entry bulletin-entry-{{ item.category }}" data-bulletin-group="{{ bulletin_group }}">
      <div class="bulletin-date-block">
        <time datetime="{{ item.date }}">{{ item.date_label }}</time>
        <span>{{ item.kicker }}</span>
      </div>
      <div class="bulletin-entry-copy">
        <p>{{ item.category_label }}</p>
        <h3>{{ item.title }}</h3>
        <div>{{ item.summary }}</div>
      </div>
      <div class="bulletin-entry-action">
        {% if item.url %}
          {% if item.external %}
            <a href="{{ item.url }}">{{ item.link_label }} <span aria-hidden="true">↗</span></a>
          {% else %}
            <a href="{{ item.url | relative_url }}">{{ item.link_label }} <span aria-hidden="true">→</span></a>
          {% endif %}
        {% endif %}
      </div>
    </article>
    {% endfor %}
  </div>
</section>

<section class="bulletin-note" aria-label="기록 원칙">
  <p class="section-index">Archive Note</p>
  <h2>공동체의 주요 이정표를 기록합니다.</h2>
  <p>연구 공개와 개정, 학급 탐구와 공동체 운영의 주요 변화를 선별했습니다. 분리 이전의 상세한 기록은 <a href="https://sunhoyoon-hub.github.io/KSI-Lab/bulletin/">KSI-Lab 소식 기록실</a>에서 볼 수 있습니다.</p>
</section>
