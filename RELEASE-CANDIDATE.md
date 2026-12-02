# GauRush website — release candidate 1

Approved baseline: commit 404d4b2128fa9718491b5238284457f63a23092c (homepage blob 7c20da514baa7c3f5a49bbe9da5a583a22296708).
Experimental deployment: https://t28tqs.github.io/Experimental-GauRush-Web-Design/
Deployment run: https://github.com/T28tqs/Experimental-GauRush-Web-Design/actions/runs/46983051468 (success).

## Verified
- JavaScript parses; eight chapters, no duplicate IDs, all literal $() DOM references exist.
- Seven approved transition implementations match the approved scroll-engine source exactly.
- Approved hero smear, introduction spatial arrays, showcase dot waves and footer magnetic effect present in source.
- Main HTML and logo approximately 92 KB combined, excluding external fonts and development laboratories.
- Windows installer asset exists in GauRush GitHub release v0.32.0.
- Browser text snapshot provides evidence of page content, not visual or frame-rate certification.

## Acceptance criteria
Composition/layout 25%; typography 20%; graphic identity 20%; motion 15%; UX 10%; technical performance 10%. Creative approvals recorded in conversation. No invented numerical scores. Remaining manual validation: desktop/tablet/mobile visual layouts, actual frame timing, forward/reverse motion, controls and touch interactions, reduced motion, real network load and fonts. 60 FPS is a target, not a measured result.

## Release boundary
No production repository changes. Release candidate is the approved experimental homepage, unchanged. Restore index.html from baseline commit above if later edits need rollback. Existing labs retained as independent references. Production promotion requires explicit approval.