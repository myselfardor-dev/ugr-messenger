# UGR Control Center: 30 additions

The control center is opened from the **⚙ Инструменты** button in the sidebar. Preferences are stored in localStorage per signed-in account and can be reset from the panel. No database schema or existing user data is changed.

## 15 interface and behavior preferences

1. Enter sends a message; Shift+Enter still inserts a newline.
2. Compact chat list.
3. Compact message bubbles.
4. Optional incoming-message sound.
5. Reduced-motion mode.
6. Show or hide chat previews.
7. Show or hide online/last-seen statuses.
8. Automatic scroll-to-bottom toggle.
9. Confirm before deleting messages.
10. Show or hide delivery/read markers.
11. Focus mode for the sidebar.
12. Adjustable interface text scale.
13. Adjustable message-bubble corner radius.
14. Accent color presets.
15. Conversation background presets.

## 15 conversation tools

16. Export the currently loaded conversation as TXT.
17. Export the currently loaded conversation as JSON.
18. Copy all currently loaded messages.
19. Copy the last loaded message.
20. Show loaded-conversation statistics.
21. Clear the current chat draft.
22. Mark incoming messages as read.
23. Jump to the first currently loaded message.
24. Jump to the latest message.
25. Reload the current conversation.
26. Insert today's date in the composer.
27. Insert a quick sparkle symbol.
28. Open your own profile editor.
29. Copy your public profile link.
30. Save and insert a custom message signature.

## Scope and limitations

- Exports and statistics include messages currently loaded in the conversation view (up to the existing loader's limit), not a full server-side archive.
- Preferences are local to this browser/device. They do not sync across devices.
- Existing Supabase schema, authentication, messages, and account data are untouched by this feature pack.
- Browser end-to-end testing is still required for final acceptance.
