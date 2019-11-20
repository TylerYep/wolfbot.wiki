
# Future Development Todos
* Big Directional Goals:
  * Host on AWS
  * UI and secure move API
  * Multiple Statements
  * Predictions with constraint satisfaction heuristics: https://simpleai.readthedocs.io/en/latest/constraint_satisfaction_problems.html

* Unit Testing:
  * Wolf_inds isn't used in stats.py
  * Insomniac testing is very confusing to me.
  * Test constructors more thoroughly.
  * Make_prediction needs more thorough testing.
  * Should all object constructors take in a list and convert it to a tuple manually, for easy JSONing?

* Design Considerations:
  * game_roles and original_roles in the classes for each role: different for each awake_init function? Causes a lot of pylint issues. I could find how many to pass in one_night.
  * Rethink Wolf characters and how the class mechanics work before writing their tests. This may be the next big step in the project, or I might go back to multi-statement.
  * Should have statements on init like all of the other characters. The reason I didn't originally was to trim the set using previous statements.
  * new_role should be a learnable vector or a dict that gets updated as the probability of change increases.
  * Creating a directed statement index dependency graph to use in conjunction with the solver. Find the hubs and find statements that don't connect very much with the graph.

* Small Stories:
  * Make train.py run from main.py
  * better eval function for minion / tanner / wolf
