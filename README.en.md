# Women, Peace and Security: Women's Participation in Conflict Prevention, Mediation and Peacebuilding under UNSCR 1325

- **Date**: 2026-12-03 (Asia/Shanghai)
- **Field**: Peace (Nobel Peace-track candidate theme)
- **Status**: Open — issue survey and open questions, **NOT proved**

> This repository is one of the "Nobel frontier candidate topics" surveys: a bilingual summary of a public issue and its institutional lineage. It does **not** predict an award and does not represent original research conclusions.

## 1. Background

The Women, Peace and Security (WPS) framework centres on a core proposition: women are not only passive victims of armed conflict; they are also key actors in conflict prevention, mediation, ceasefire monitoring, post-war recovery and peace institution-building. At the same time, women and girls in conflict-affected regions still bear a disproportionate burden of violence, discrimination and poverty.

Institutional milestones (verified from public UN documents and official reporting):

- **1979**: The UN General Assembly adopted the Convention on the Elimination of All Forms of Discrimination against Women (CEDAW), a core human rights treaty for the international protection of women's rights.
- **1995**: The Fourth World Conference on Women adopted the Beijing Declaration and Platform for Action, a milestone for global gender equality.
- **31 October 2000**: The UN Security Council adopted **Resolution 1325**, the first Security Council resolution specifically focused on women's roles in conflict and peace processes, establishing the basic framework for women's equal participation in peace processes and the protection of women and girls in conflict.
- **2008**: The Security Council adopted Resolution 1820, focused specifically on sexual violence in armed conflict; a series of subsequent WPS-themed resolutions progressively expanded this normative system.
- **2010**: The UN General Assembly established **UN Women** by resolution, to coordinate the advancement of global gender equality and women's empowerment.
- **27 October 2026**: The Security Council held an open debate on Women, Peace and Security; the UN Secretary-General's related report noted that still **more than 700 million women and girls** live in conflict-affected areas.

Nobel Peace Prizes have previously recognised individuals associated with women's contributions to peace (e.g. Leymah Gbowee and others in the 2011 Liberian peace process; Malala Yousafzai in 2014). The 2026 Peace Prize was awarded to South African international judge Navi Pillay. This topic focuses on institutional and issue lineage; it does not re-nominate past laureates and does not predict any living individual's award.

## 2. Open Questions

- To what extent, and through what mechanisms, does the meaningful participation of women in mediation and peace negotiations improve the inclusiveness and sustainability of agreements? How strong and generalisable is the existing empirical evidence?
- To what degree are the protection needs of women and girls in conflict-affected regions (including sexual violence, food and livelihoods, legal redress and participation in decision-making) reflected in national action plans and international peacekeeping deployments?
- Which implementation gaps exist between WPS norms (Security Council resolutions) and grassroots practice — in resources, data, leadership and institutional incentives?

## 3. Expected Contribution

- Survey the institutional lineage, key documents and public statistical framing of the WPS framework in bilingual entries for later tracking;
- Organise the above open questions into a searchable issue list for further policy research, academic review or formal modelling;
- Keep the bilingual structure consistent with the central index repository `doubao-nobel-lean4-skill`.

## 4. Limitations and Risks

- This repository is an issue survey; no primary empirical research was conducted. Conclusions vary widely across regions and conflict types and should not be reduced to a single causal claim.
- Statistical definitions differ across UN bodies and countries; figures should be read against the original reports.
- The Peace Prize selection process is confidential; public opinion, betting odds and nominations do not represent the Committee's position.
- This topic is a legal–policy–humanities issue with **no suitable mathematical statement that can be directly formalised as a Lean 4 proposition**; per convention, `Topic.lean` is therefore omitted.

## 5. References

1. Permanent Mission of the People's Republic of China to the UN: Statement by Ambassador Fu Cong at the Security Council open debate on Women, Peace and Security (2026-10-28): https://un.china-mission.gov.cn/zgylhg/202610/t20261028_12048080.htm
2. Xinhua: China calls for a peaceful and stable environment for women (2026-10-28): http://www.xinhuanet.com/20261028/1ea5f0dc87eb47168c25fec7c2144beb/c.html
3. China Human Rights Network: 100 years of women's rights development in China (CEDAW and Beijing Declaration lineage, 2022-01-20): https://www.humanrights.cn/2022/01/20/49546add3ff511ee87f90c42a1073f92.html
4. State Council of the People's Republic of China: White paper on China's practices and achievements in advancing women's all-round development in the new era (2025-09): https://www.gov.cn/zhengce/202509/content_7041431.htm

> These links are public sources retrieved in this round. Full resolution texts and original statistics should be verified against the UN official website and the corresponding official reports.

## 6. Repository Structure

```
doubao-nobel-women-peace-security-skill/
├── README.md            # Chinese summary
├── README.en.md         # English summary, aligned section-by-section with the Chinese
├── lakefile.toml        # Lake configuration (lean_lib: NobelDaily)
├── lean-toolchain       # Lean toolchain pin: v4.37.0-rc1
├── .gitignore
└── CHANGELOG.md         # Bilingual changelog
```

## 7. Honest Boundaries

- "Award-worthy" is a topic selection judgement based on public visibility, influence and existing institutional contribution; it is **not an award prediction** and does not represent original research, literary, legal or policy conclusions.
- The cloud environment has no Lean toolchain or Mathlib cache; `lake build` is not guaranteed to pass. This repository does not provide a `Topic.lean` and contains no completed proof.
- No token, password or credential is written into any repository file or commit message.

## 8. License

Text and configuration in this repository are released under **Apache-2.0**; external material in References remains the copyright of its original authors/ organisations.
