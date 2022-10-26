The bot provides seven user commands:
- `/solve` [PLAYER] marks reached levels as solved once provided with a correct solution.
- `/unlock` [PLAYER] marks hidden levels as reached so it can be solved later.
- `/continue` [PLAYER] returns a list of your currently active levels.
- `/recall` [PLAYER] returns the url and solution of the level specified given that you have already solved it.
- `/skipto` [PLAYER] allows players to skip to a certain level by providing the url and authentication for it.
- `/setprogress` [ADMIN] marks a level as either solved or reached, as well as all of its prerequisites as solved for a specific user.
- `/resetuser` [ADMIN] resets all of a user's progress.