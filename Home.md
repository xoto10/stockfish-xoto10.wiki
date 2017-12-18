Welcome to the stockfish-xoto10 wiki!

    diff --git a/src/search.cpp b/src/search.cpp
    index ed01e0d..ddf66fd 100644
    --- a/src/search.cpp
    +++ b/src/search.cpp
    @@ -172,6 +172,7 @@ void Search::clear() {
       Threads.main()->wait_for_search_finished();
     
       Time.availableNodes = 0;
    +  Time.minThinkingTime = -1;
       TT.clear();
     
       for (Thread* th : Threads)
    diff --git a/src/timeman.cpp b/src/timeman.cpp
    index 0c52246..0244ffd 100644
    --- a/src/timeman.cpp
    +++ b/src/timeman.cpp
    @@ -28,6 +28,8 @@ TimeManagement Time; // Our global time management object
     
     namespace {
     
    +  const double FixedLimit = 0.35;
    +
       enum TimeType { OptimumTime, MaxTime };
     
       int remaining(int myTime, int myInc, int moveOverhead, int movesToGo,
    @@ -57,11 +59,18 @@ namespace {
     
             ratio *= 1 + inc / (myTime * 8.5);
         }
    -    // Otherwise we increase usage of remaining time as the game goes on
    +    // For games with increment we increase usage of remaining time as the game goes on
    +    else if (inc)
    +    {
    +        double k = 1 + 20 * moveNum / (500.0 + moveNum);
    +        ratio = (type == OptimumTime ? 0.017 : 0.07) * (k + inc / myTime);
    +    }
    +    // Otherwise we have a sudden death game, make sure ratio <= FixedLimit
         else
         {
             double k = 1 + 20 * moveNum / (500.0 + moveNum);
             ratio = (type == OptimumTime ? 0.017 : 0.07) * (k + inc / myTime);
    +        ratio = std::min(FixedLimit, ratio);
         }
     
         int time = int(std::min(1.0, ratio) * std::max(0, myTime - moveOverhead));
    @@ -105,11 +114,21 @@ void TimeManagement::init(Search::LimitsType& limits, Color us, int ply)
           limits.npmsec = npmsec;
       }
     
    -  int moveNum = (ply + 1) / 2;
    +  optimumTime = maximumTime = limits.time[us] + limits.inc[us];
     
    +  int moveNum = (ply + 1) / 2;
       startTime = limits.startTime;
    -  optimumTime = remaining(limits.time[us], limits.inc[us], moveOverhead,
    -                          limits.movestogo, moveNum, ponder, OptimumTime);
    -  maximumTime = remaining(limits.time[us], limits.inc[us], moveOverhead,
    -                          limits.movestogo, moveNum, ponder, MaxTime);
    +
    +  int t1 = remaining(limits.time[us], limits.inc[us], moveOverhead,
    +                     limits.movestogo, moveNum, ponder, OptimumTime);
    +  int t2 = remaining(limits.time[us], limits.inc[us], moveOverhead,
    +                     limits.movestogo, moveNum, ponder, MaxTime);
    +  if (limits.inc[us] == 0)
    +  {
    +      t1 += Time.minThinkingTime;
    +      t2 += Time.minThinkingTime;
    +  }
    +
    +  optimumTime = std::min(t1, optimumTime);
    +  maximumTime = std::min(t2, maximumTime);
     }
    diff --git a/src/timeman.h b/src/timeman.h
    index c22c8c2..d1bdc8d 100644
    --- a/src/timeman.h
    +++ b/src/timeman.h
    @@ -36,6 +36,7 @@ public:
       int elapsed() const { return int(Search::Limits.npmsec ? Threads.nodes_searched() : now() - startTime); }
     
       int64_t availableNodes; // When in 'nodes as time' mode
    +  int minThinkingTime;
     
     private:
       TimePoint startTime;
    diff --git a/src/uci.cpp b/src/uci.cpp
    index fc66f0b..a4dd085 100644
    --- a/src/uci.cpp
    +++ b/src/uci.cpp
    @@ -132,6 +132,11 @@ namespace {
             else if (token == "infinite")  limits.infinite = 1;
             else if (token == "ponder")    ponderMode = true;
     
    +    if (Time.minThinkingTime < 0)
    +        //Time.minThinkingTime = std::min(20, limits.time[pos.side_to_move()] / 15000);
    +        // minThinkingTime (sudden death games) scaled for 20s at 5min+0
    +        Time.minThinkingTime = std::min(20, int(std::pow(limits.time[pos.side_to_move()], 1.5) / 8215838.4));
    +
         Threads.start_thinking(pos, states, limits, ponderMode);
       }
    
