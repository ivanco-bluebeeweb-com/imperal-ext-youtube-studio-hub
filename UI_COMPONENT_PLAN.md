# Youtube Studio Hub — UI component plan

Источники: `Docs/session-notes/UI_COMPONENT_VOCABULARY.md`, `UI_INTERFACE_STANDARD.md`,
`concepts/panels.md`. Основано на функционале `youtube-studio-hub`.

## 1. Компоненты

| Экран | Примитивы | Почему именно эти |
|---|---|---|
| Sidebar (left) | `ui.Column`(align="start") + `ui.Text`(channel name) + `ui.Divider` + navigation `ui.ListItem`(Content/Analytics/Comments/Content Ideas) + `ui.Button`("App settings") | Без карточек по стандарту. |
| Channel Videos List (center, `center_overlay=True`) | `ui.Stats`(Views this month/Subscribers/Watch time) + `ui.DataTable`(image thumb via `ui.Image` в ячейке, title, views, likes, published date; sortable) | Табличный обзор загруженных видео с превью и метриками. |
| Video Detail | Back-button + `ui.KeyValue`(title/description/tags/visibility) + `ui.Chart`(type="line" — views over time) + `ui.Row`(Button "Update Metadata", "Set Thumbnail") | `Chart` line для тренда просмотров видео. |
| Update Metadata Form | `ui.Form`(action="update_video_metadata") + `ui.Input`(title) + `ui.TextArea`(description) + `ui.TagInput`(tags) + `ui.Select`(visibility, options=[public,unlisted,private]) | Прямая форма редактирования метаданных видео. |
| Channel Analytics | `ui.Stats`(Views/Watch time/Subscribers gained-lost за период) + `ui.Chart`(type="line" — views trend) + `ui.Chart`(type="bar" — traffic sources) | Две разные визуализации для разных срезов аналитики канала. |
| Top Videos Report | `ui.DataTable`(title, views, likes, comments; sortable) | Табличный рейтинг видео по просмотрам за период. |
| Comments Moderation | `ui.DataTable`(author, text preview, video, status Badge published/held/rejected; sortable, selectable=True, bulk_actions=[Approve, Reject]) | Массовая модерация комментариев — bulk_actions закрывает частый сценарий. |
| Content Ideas Board | `ui.List`(ideas: title direction, target keyword, status Badge idea/planned/filmed/done) | Простой список идей с их стадией — линейная последовательность, не Kanban. |
| App Settings | `ui.Accordion`([Connected Accounts, Switch Account, AI Ideas Toggle]) | Централизованные настройки по стандарту. |

## 2. User flow (валидно по panel lifecycle)

1. **SESSION INIT** → `__panel__yt_sidebar` рендерит channel + разделы,
   `auto_action` открывает Channel Videos List.
2. Клик на видео → Video Detail — `Chart` тренда просмотров, кнопки метаданных.
3. "Update Metadata" → Update Metadata Form → `ui.Call("update_video_metadata")`
   → `refresh_panels`.
4. Channel Analytics и Top Videos Report — отдельные пункты сайдбара.
5. Comments Moderation: selectable + bulk_actions → `ui.Call("moderate_comment")`
   на выбранных строках.
6. Content Ideas Board — read-write список; клик на идею меняет статус через
   `ui.Select` на карточке (не Kanban-drag).
7. App Settings — только через кнопку в сайдбаре, единственное место со
   Switch Account/Connected Accounts.

## 3. Экраны/карточки (артефакты для реализации)

- `panels.py`: `__panel__yt_sidebar` (left).
- `panels_videos.py`: `__panel__video_list` (center, `center_overlay=True`),
  `__panel__video_detail` (center, параметризован `video_id`),
  `__panel__update_metadata_form` (center overlay).
- `panels_analytics.py`: `__panel__channel_analytics` (center),
  `__panel__top_videos_report` (center).
- `panels_comments.py`: `__panel__comments_moderation` (center, selectable+bulk).
- `panels_ideas.py`: `__panel__content_ideas_board` (center).
- `panels_settings.py`: `__panel__app_settings` (center overlay, Accordion,
  connected accounts + switch account).
