# Guidelines for QA

## Test completed tasks

1. In the Project board of the repository go into the tab `🏠 𝚀𝙰`

1. Test all tasks in column `ǫᴀ: 🛖 Merged. Test Dev`

1. If the task is done ✅**CORRECTLY**:
   - move it further to `ǫᴀ: ✅ Ready for Prod` (this can be done by changing the task **Status** to `ǫᴀ: ✅ Ready for Prod` in the right sidebar within the task)

1. If you found 🚫**MISTAKES** in the task:
   - follow instructions from the section below [What to do when a task fails testing](#what-to-do-when-a-task-fails-testing)

1. After a sufficient number of tasks have been tested in **dev**, the team lead deploys them to **production**.
   - It is preferable to do this when there are none (or almost none) of the tasks with the status `ǫᴀ: 🛖 Merged. Test Dev`, to avoid deploying tasks to production that haven't been tested in **dev**.

1. After the deployment to **production**, the PM changes the status of all tasks `ǫᴀ: ✅ Ready for Prod` and `ǫᴀ: 🛖 Merged. Test Dev` (if there are any) to the status `ǫᴀ: 🏠 Deployed. Test Prod`.

    **NOTE:** Obviously, if a task was not tested in **dev** and went straight to **production**, then testing it in dev does not make sense anymore, and it should be tested directly in **production**.

1. Test all tasks in the column `ǫᴀ: 🏠 Deployed. Test Prod`

1. If the task is working ✅**CORRECTLY**:
   - move it to `✅ Done` (this can be done by changing the task **Status** to `✅ Done` in the right sidebar within the task)

1. If you found 🚫**MISTAKES** in the task:
   - follow instructions from the section below [What to do when a task fails testing](#what-to-do-when-a-task-fails-testing) and keep this task in the same column till all the related bugs are fixed.

## What to do when a task fails testing

If you found mistakes during testing the task, follow these steps:

1. **Create new issues**
   - Create a new item for a bug
   - Describe the problem and necessary fixes in detail - specify ER (Expected Result) and AR (Actual Result) with screenshots and device, browser and its version
- Click on the `Convert to issue` icon that appears to the right of the item (an icon which looks like a circle with the dot inside)
- Assign subtasks to the same developer who was assigned to the original task
- Set the same **Milestone** as the original task

2. **Leave a comment in the original task**
   - Open the original task
   - Leave a comment with the result of your testing and link the issues that you've created for bugs

3.  **Move bugs**
   - Move all created issues to the `ᴅᴇᴠ: 🎁 Todo` column (this can be done by changing the task **Status** to `ᴅᴇᴠ: 🎁 Todo` in the right sidebar within the task)

4. **Update the status of the original task**
   - Move the original task (where you found bugs) to the `ǫᴀ: 🚫 Testing in Dev failed` column (this can be done by changing the task status to `ǫᴀ: 🚫 Testing in Dev failed` in the right sidebar within the task)

5. Wait until the developer completes all related bugs

6. When all bugs have been completed and tested in dev, move the original task to the `ǫᴀ: ✅ Ready for Prod` column (this can be done by changing the task **Status** to `ǫᴀ: ✅ Ready for Prod` in the right sidebar within the task)
