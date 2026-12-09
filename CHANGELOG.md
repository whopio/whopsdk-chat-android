# Changelog

## [0.1.6] - 2026-12-05

- A message sent or received as email shows as an email card with its sender, recipients, subject and a preview. Tapping it, or Show full email, opens the whole email in a sheet. Before this, such a message showed only its text and attachments. Links inside the full email open in the browser and don't reach the host as `ChatEvent.UrlTap`.
- Messages an automation posts from the user's account show on the incoming side, as on web. Before this, the `IMessage` style showed them as the user's own messages.
- Group chat details no longer crash when two or more members have no membership ID. Those members show no remove button.
- A chat video playing with sound pauses when headphones are unplugged or a Bluetooth headset disconnects, instead of carrying on through the speaker. Muted videos keep playing.
- A link in a sent message gets one preview, without the punctuation after it: `https://whop.com/blog.` at the end of a message previews `https://whop.com/blog`, and a link sent twice previews once. A link written without `https://`, like `whop.com`, previews `https://whop.com`; before this it was sent as written, and its preview never loaded. Text whose ending isn't a real top-level domain, like `file.txt`, no longer gets a preview, and neither do file names like `README.md` or `app.py` and the part of an email address before the `@`.
- Search fields keep their height when the user types. Before this, the clear button made them taller and moved everything below.
- A DM with a suspended account says "This account has been suspended."
- The same emoji sent in different encodings shows as one reaction pill with the combined count, and selecting or removing it acts on all of them. Before this, it could show as several pills.
- The SDK depends on OkHttp's `logging-interceptor` 5.3.2, matching the `okhttp` 5.3.2 it already required. 0.1.5 asked for 4.12.0.
- For Whop's own apps, behind `@WhopInternalApi`: `WhopSDK.sendMessage` sends a message with text and files to a channel with no chat view on screen, once `WhopSDK.configure` has run in that process. Each `WhopOutgoingFile` can carry its type; without one, the file's extension sets it. Links in the text get previews, found the same way as in the chat view. It returns `WhopSendResult.Sent`, `Failed(message, retryable)` or `NotConfigured`. Calling it again with the same id from `WhopSDK.newMessageId()` never posts a second message or uploads the files again, so a background job can retry it. It takes the `WhopSDK.userId` from when the send was queued, so a retry fails instead of posting after someone else signs in.
- When a file finishes uploading but the server is still processing it after five minutes, as a long video can be, `sendMessage` returns a retryable failure and keeps that file's id for the signed-in user. The same happens when the connection drops while the SDK checks an uploaded file. The SDK keeps the id as soon as the file is uploaded, so a send cancelled while it waits keeps it too. The message's other files still upload in that attempt. A retry checks the same file again instead of uploading it a second time. If the server failed to process it, no longer has it, or still hasn't finished it after that second check, the retry uploads it once more.
- Also internal: `WhopSDK.showSending` shows a queued message in its chat at once, with a spinner over its files, even offline. `sendMessage` with the same id replaces it with the uploaded message in the same place. A send that fails for good removes it, `WhopSDK.discardUnsent` removes it when the host gives up, and signing out removes it with the user's other messages.
- Also internal: `WhopDMsListView(rowProvider, …)` takes `selectedChannelIds` and `onToggleChannel` to pick several chats. Each row shows a checkbox, pinned chats join the list, and filters, row menus and support tickets are hidden. With `selectedChannelIds` left null the list works as before.
- Apps that call the internal `WhopDMsListView(rowProvider, …)` overload must be rebuilt: the new parameters change its compiled signature. Public APIs are unchanged.

## [0.1.5] - 2026-11-30

- `WhopChatView(hideRepliesInConversation = true)` keeps thread replies out of the main conversation, as the iOS SDK's option does. Each parent message keeps its reply count, which opens the thread. Opening a link or search result that points at a hidden reply opens its thread at that reply. It's off by default and only applies when `threadsEnabled` is on.
- Reply counts show the avatars of the people who replied, and there is less space below each message.
- `WhopChatStyle` sets the message layout: `IMessage` bubbles, the default, or `Discord`, a compact layout that matches the iOS SDK's Discord style. Pass it as `style` to `WhopChatView`, `WhopChatThreadView` and `WhopSearchView`, and as `chatStyle` to `WhopDMsListView`.
- Images and videos in chat load optimized versions when the server has them, and the original otherwise.
- Reply previews load with their messages. Before this, the SDK fetched each replied-to message that wasn't cached on its own, so reply previews could appear late.
- A DM keeps the other person's name and avatar after they leave it. Before this, the DM lost its name or disappeared from the list. Their avatar is dimmed and their online status is hidden.
- Apps built against 0.1.4 must be rebuilt: the new parameters change the compiled signatures of `WhopChatView`, `WhopChatThreadView`, `WhopDMsListView` and `WhopSearchView`.

## [0.1.4] - 2026-11-22

- Tapping an image or video in chat no longer rotates the screen. The media viewer now keeps the host app's orientation and respects the user's auto-rotate setting. Before this, it asked Android to follow the sensor whatever that setting was. On a phone held off upright with auto-rotate locked, the screen turned to landscape and back. In a host whose activity is recreated on rotation, as WhopX's is, the viewer closed before it appeared.
- The media viewer stays open when the host's activity is recreated, for example when the user rotates the phone with auto-rotate on. Before this, the rotation closed it.
- The video full screen button is hidden in the media viewer, since full screen worked by forcing a rotation. When auto-rotate is on and the host app allows landscape, turning the phone still shows a video full screen. In a host whose activity is recreated on rotation, the video starts again from the beginning.

## [0.1.3] - 2026-11-18

- Channels in `WhopDMsListView` (`showsChannels = true`) show as unread when their latest post from someone else is newer than the user's last view, as the iOS SDK does. Before this, the list used only the server's unread flag and notification badges, which the SDK never loads, so channels rarely showed as unread.
- `WhopChatView` marks a channel read while the user is at the bottom of it, and again as new posts arrive. Before this, only opening a channel from `WhopDMsListView` marked it read.

## [0.1.2] - 2026-11-12

- Live chat: the SDK now opens its realtime connection while a user is signed in and one of its views is on screen, as the iOS SDK does, so typing indicators, new messages, reactions, read receipts and DM online status update without a refresh. Before this, the SDK never connected, so none of these arrived and the user's own typing was never sent.
- The connection closes a second after the last SDK view leaves the screen, 15 seconds after the app goes to the background, and on `WhopSDK.signOut`. It reopens when a view returns. After a drop it retries after about three seconds, doubling up to a minute between attempts, with each wait randomized. Hosts don't need to call anything.

## [0.1.1] - 2026-11-10

- `DMChannel.otherUser` and `DMChannel.members`, as `WhopUserSummary` values with each person's username, name and avatar.
- Apps built against 0.1.0 must be rebuilt: the new fields change `DMChannel`'s compiled constructor and `copy()`, so 0.1.0 code that creates or copies a `DMChannel` fails at runtime with 0.1.1. Code that only reads it is unaffected.

## [0.1.0] - 2026-11-09

- First release, for WhopX Android.
- `WhopSDK.configure` with a `WhopTokenProvider`, and `WhopSDK.signOut`.
- `WhopChatView`, `WhopChatThreadView`, `WhopDMsListView` and `WhopSearchView`, with `ChatEvent`, `DMsListEvent` and `SearchEvent`.
- Context menus through `WhopContextMenu`, and theming through `WhopChatTheme` and `WhopChatTint`.
