# xx_igo_260311_triage

Igor's triage repo — large binary artifacts from igo-inbox.

Part of the triage repo rotation pattern:
- Main repo (`igo-inbox`) stays logic/metadata/knowledge only
- Binaries (PDFs, audio, video) live here
- Each file has a `.meta.yaml` pointer in `igo-inbox/inbox/`
- Rotate when repo approaches ~800 MB

Naming: `xx_igo_YYMMDD_triage` — `xx_` sorts to bottom of org listing, date = creation, chronological ordering.

Cross-repo addressing: `(xx_igo_260311_triage, <commit>, <path>)`
