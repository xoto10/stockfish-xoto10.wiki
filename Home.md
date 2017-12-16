Welcome to the stockfish-xoto10 wiki!
diff --git a/src/timeman.cpp b/src/timeman.cpp
index 67c0029..6f00350 100644
--- a/src/timeman.cpp
+++ b/src/timeman.cpp
@@ -59,7 +59,13 @@ namespace {
 
         ratio *= 1 + inc / (myTime * 8.5);
     }
-    // Otherwise we increase usage of remaining time as the game goes on
+    // For games with increment we increase usage of remaining time as the game goes on
+    else if (inc)
+    {
+        double k = 1 + 20 * moveNum / (500.0 + moveNum);
+        ratio = (type == OptimumTime ? 0.017 : 0.07) * (k + inc / myTime);
+    }
+    // Otherwise we have a sudden death game
     else
     {
         double k = 1 + 20 * moveNum / (500.0 + moveNum);
@@ -113,3 +119,28 @@ void TimeManagement::init(Search::LimitsType& limits, Color us, Position& pos)
   maximumTime = remaining(limits.time[us], limits.inc[us], moveOverhead,
                           limits.movestogo, pos, ponder, MaxTime);
 }
+
+
+
+-  optimumTime = maximumTime = std::max(limits.time[us], 20);  // minThinkingTime);
+-
+-  const int MaxMTG = 50; // MoveHorizon;
+-
+-  // We calculate optimum time usage for different hypothetical "moves to go"-values
+-  // and choose the minimum of calculated search time values. Usually the greatest
+-  // hypMTG gives the minimum values.
+-  for (int hypMTG = 1; hypMTG <= MaxMTG; ++hypMTG)
+-  {
+-      // Calculate thinking time for hypothetical "moves to go"-value
+-      int hypMyTime =  limits.time[us]
+-                     + limits.inc[us] * (hypMTG - 1)  // remove the -1?
+-                     - moveOverhead * (2 + hypMTG);
+-
+-      hypMyTime = std::max(hypMyTime, 0);
+-
+-      int t1 = minThinkingTime + remaining<OptimumTime>(hypMyTime, hypMTG, ply, slowMover);
+-      int t2 = minThinkingTime + remaining<MaxTime    >(hypMyTime, hypMTG, ply, slowMover);
+-
+-      optimumTime = std::min(t1, optimumTime);
+-      maximumTime = std::min(t2, maximumTime);
+-  }
