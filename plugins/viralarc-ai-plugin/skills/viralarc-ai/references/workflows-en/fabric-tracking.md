# Fabric: Threads Post Trend Tracking

Fabric follows selected public Threads URLs over time. Topic Patrol discovers
posts by topic and keywords; these are separate workflows. A connected social
account is not required for Fabric.

1. Use `list_post_tracking_projects` to find the intended project. Create one
   with `create_post_tracking_project`; new projects are paused. Choose a name
   and a supported sync interval with the user.
2. Use `add_tracked_threads_post` for each requested public Threads URL.
   Re-adding a saved URL is deduplicated. Adding it does not prove that a fresh
   crawl completed or that every comment was collected.
3. Use `update_post_tracking_project` to rename, pause, resume or change the
   interval. Activating a project starts the existing scheduled, credit-consuming
   syncs. Do not enable ongoing charges merely to answer a read-only question.
4. Use `list_tracked_threads_posts` to inspect capture times, next scheduled sync,
   crawl state and comment coverage. `waiting_for_credits` is distinct from an
   empty post or a completed run.
5. Use `get_tracked_threads_post` for historical metric samples and cached public
   comments. Follow the separate metric and comment cursors; avoid counting
   repeated records twice when one stream has finished. Report capture times,
   unavailable metrics and partial comment coverage.
6. Use `remove_tracked_threads_post` only for an intended stop-tracking request.
   This never deletes the original Threads post.

Example: “Track these three public Threads posts every hour, then compare their
view and reply growth using the saved readings.”
