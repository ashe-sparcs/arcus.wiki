Pull Request #26: change from equal comparison to assignment (merged to master)

Summary: scripts/etc/arcus.sh line 74 changed from == to =. Changed equal comparison to assignment.

Change Detail:
scripts/etc/arcus.sh:74
-      CURR_IP==$(hostname -I)
+      CURR_IP=$(hostname -I)

Why it changed:
CURR_IP is variable and $(hostname -I) should be stored into the variable. line 74 statement is not in if, while, etc so it should not be predicate statement.



