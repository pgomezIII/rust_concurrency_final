## Cycle 1

# 0. Perplexity

We are given an existing project that contains some issues we are to try and fix. We are to find the cause of the problems in order to improve the time it takes to complete all the jobs. We are given instructions that the program must follow and rules to only make changes to src/solutions.rs and src/tests.rs.

# 1. Comprehension

Before making any changes, we need to understand what the program is supposed to do based on CLIENT.md. We can also run the tests to see where we are at with the program and see what is working and what is not.

# 2. Engagement

--Attempt 1--
I tried checking the Rust and Cargo versions as well as trying to run the tests in my Codespace but ran into issues as they resulted in "command not found" errors.

--Consult 1--
I quickly asked ChatGPT to find what I need to install for my extensions since I usually install extensions for java and dart projects.

--Implement 1--

I then set up my Codespace to able to get the rust program working.

--Attempt 2--
I ran cargo test --all-targets before making any changes to the original code.

Test Results: 
10 Passed, 7 failed, 1 ignored.

--Attempt 3--
I ran cargo run --release to see how long the original program takes to complete all 1,000 jobs.

The results were:

Completed jobs: 1000/1000
Total completion time: 201.01 seconds
Average wait time: 89342.03 ms
Average turnaround time: 89542.94 ms
Peak reserved slots: 8/8
Peak budget: 35/100
Final reserved slots: 0
Final budget: 0

Although the jobs were able to complete, the program did take a while to finish and only reached a peak budget of 35 our of 100.

--Attempt 4--
I tried running the comparison tests to see how the current solution performs against the baseline. However, the test was ignored and did not run.

-- Consultation 2--
I asked ChatGPT about the results from the tests and it did confirm that the jobs are executing one at a time instead of concurrently resulting in the long run time. 

It also helped me run the comparison test by using --ignored flag

--Implementation 2--
I ran the comparison test cargo test --release compare_solution_with_baseline -- --ignored --nocapture

The results: 
Baseline: 211.193 seconds
Solution: 211.181 seconds
Time saved: 0.01%
Test result: Passed

The results show that the current solution is barely any faster than the baseline.

# 3. Discourse

After running the tests and comparing the performance, I now have a better understanding of the current state of the program. Even though the 1000 jobs were completed, seven tests failed, and the solution barely had any improvement over the baseline due to the workers not executing concurrently as intended.

# 4. Reflection

I learned that just because the program completes all its jobs does not mean it is working correctly or efficiently. Running the original program before making any changes gives me something to compare against as I fix the issues.


## Cycle 2 - Concurrency Issue

# 0. Perplexity

The program took a while to complete even with the original solution barely being an improvement to the baseline even though there are eight worker threads. The concern was that it felt as there was only one worker on the jobs instead of all eight.

# 1. Comprehension

We know that the threads are not working concurrently and instead only one thread works on one job until completion until starting the next one. They should all be working at the same time.

Looking at the run_worker function in solution.rs, the mutex was being locked inside the while let statement.

# 2. Engagement

--Attempt 1--

We first start by looking at the worker function to understand how the workers receive and execute jobs.

--Consultation 1--

I asked ChatGPT about the mutex inside the while let statement. I learned that the mutex guard can remain active throughout the loop body, this keeps the mutex locked while the single worker executes its job preventing other workers from receiving jobs.

To fix this we could receive the job separately so that the mutex can be released before the job begins executing.

--Implementation 1--

Before making changes to solution.rs, we added a new test called workers_execute_concurrently to test.rs.

The test creates eight jobs and checks whether the execution times of any two jobs overlap.

I ran the test using: cargo test workers_execute_concurrently -- --nocapture

The test failed with the message "Workers are not executing concurrently." The jobs were able to complete, but they executed one at a time and took around 162 ms to finish.

--Attempt 2--

I changed the while let statement in the run_worker function to a loop and placed the code that receives the job inside a separate block. I also used a match statement to check whether a job was received or the channel was disconnected.

--Implementation 2--

After making the changes, I ran the same test again.

This time, the test passed and all eight workers were able to start their jobs before the first job finished.

Results:

Before: 162 ms
After: 37 ms
Time reduction: 77.16%
Test result: Passed

I also ran cargo test --all-targets to make sure the changes did not cause any previously passing tests to fail.

# 3. Discourse

The issue was that the mutex was being held for longer than necessary. Since the mutex was basically locked during job execution the other workers could not receive their own jobs.

By receiving the job separately, the mutex releases before the worker starts a job, which allows other workers to start their own.

The new test confirms the issue as well as the fix and improved completion time.

# 4. Reflection

I learned that just because multiple threads are created does not mean they will execute concurrently. The way mutexes are used can affect how much work the threads are able to do at the same time. Limiting how long the mutex is locked is also important as for this system, we need them to only receive a job, not the full execution of it. Also adding a test before making changes to the code is useful by helping confirm the problem as well as seeing the fix and changes after resolving the problem.



## Cycle 3 - Budget Issue

# 0. Perplexity

After fixing the worker concurrency issue, I noticed that the program was allowing jobs to exceed the maximum budget of 100. This is the next problem to figure out and solve.

# 1. Comprehension

Looking at the failed test output we saw that there were multiple jobs, each costing 35 units, that were being dispatched, which resulted in the budget exceeded the limit up to 245. Also before execution of the jobs, the budget would remain at 0 when they were dispatched.

# 2. Engagement

--Attempt 1--

I looked through the on_dispatch and on_start functions in solution.rs to understand the budget and how it is being reserved for the jobs. The functions would reserve a worker slot when dispatched but did not reserved the budget until execution.

--Consultation 1--

I asked ChatGPT why reserving the budget when a job starts causes a problem. I learned that multiple jobs could be dispatched before the workes start executing. This is where the issue is becuased the budgets are not yet reserved, which makes the manager think there is still enough budget available. To fix this we need to reserve the budget at the time of dispatch instead of execution.

--Implementation 1--

I added a new test called budget_never_exceeded to tests.rs. This test is to make sure that all eight jobs are completed, the budget never exceeds 100, and all reserved resources are released once the jobs are finished.

I also moved the budget reservation and peak budget calculation from the on_start function to the on_dispatch function. The on_start function now only keeps track of how many jobs have started.

--Attempt 2--

I ran the new test using: cargo test budget_never_exceeded -- --nocapture

The test passed. The manager only allowed two jobs costing 35 units to be reserved at a time. The highest budget usage was 70, and all eight jobs were completed in around 87 ms.

I then ran all tests using cargo test --all-targets.
Results: 16 passed, 3 failed, 1 ignored.

Four previously failing tests now pass.

# 3. Discourse

The problem was that the budget was being reserved too late. Moving the budget reservation to the on_dispatch function allows the manager to keep track of the resources that are already assigned, even if the workers have not started executing their jobs. 

The test results show that the manager now waits until enough budget becomes available before dispatching another job.

# 4. Reflection

I learned that reserving resources at the correct time is important when working with multiple threads. Even if the program keeps track of the budget, it can still exceed the limit if the budget is reserved too late.

I also learned that fixing one problem can reveal another problem that was not that noticeable before. Running tests before and after a change helps to identify and fix problems separately.


## Cycle 4 - Terminating Issue

# 0. Perplexity

We still had some tests failing after fixing the budget issue, those failed tests werer due to the note that the program shuts down during small idle times instead of when all jobs are completed.

# 1. Comprehension

Looking at the remaining failed tests I noticed that the program would complete the first job and then shut down. This was happening when the time between job arrivals was longer than the time it took to execute a job.

According to CLIENT.md, the manager should continue running during periods when there are no jobs waiting.

# 2. Engagement

--Attempt 1--

I looked through the should_stop function in solution.rs to understand how the program decides when to shut down.

The original function checks whether the queue is empty and whether the producer is done or all the jobs that have arrived so far are done.

--Consultation 1--

I asked ChatGpt about the conditions in the should_stop function and compared them to the requirements in CLIENT.md.

I learned that completing all the jobs that have arrived does not mean that you are done and can quit, the manager should only stop when the queue is actually empty and the producer is done submitting jobs.

--Implementation 1--

I added a new test called manager_survives_idle_periods to tests.rs.

The test creates five jobs that arrive 100ms apart and take 20 ms each to execute. The purpose of this test is to make sure that the manager continues running during idle periods, completes all five jobs, and releases all reserved resources at the end.

--Attempt 2--

I changed the should_stop function so that the manager only stops when the queue is empty and the producer is done submitting jobs.

I removed the condition that checked whether all the jobs that had arrived so far were completed since more jobs could still arrive later.

--Implementation 2--

After making the changes, I ran the new test using:
cargo test manager_survives_idle_periods -- --nocapture

The test passed, and all five jobs were completed in 420 ms. The manager continued running during the idle periods instead of shutting down after the first job.

I then ran all tests using cargo test --all-targets.
Results: 20 passed, 0 failed, 1 ignored

After fixing the issues I ran the program using cargo run --release to see the improved performance.
Results: 
Completed jobs: 1000/1000
Total completion time: 40.58 seconds
Average wait time: 10060.10 ms
Average turnaround time: 10269.48 ms
Peak reserved slots: 8/8
Peak budget: 100/100
Final reserved slots: 0
Final budget: 0

The original run was 201.01 seconds, so there is a major improvement in performance.

I also ran the comparison test using: 
cargo test --release compare_solution_with_baseline -- --ignored --nocapture

Results: 
Baseline: 42.718 seconds
Solution: 42.692 seconds
Time saved: 0.06%
Test result: Passed

Both the baseline and solution are significantly faster than before because they benefit from the shared fixes, though the solution is still close to the performance of the baseline.

# 3. Discourse

The problem was that the manager was treating an empty queue as a sign that there were no more jobs coming. By checking whether the producer is done, the manager can now determine when it is actually safe to shut down.

All original tests and three new tests now pass, except for the comparision test which is ignored.

We can now run the comparison test next to see how much the fixes have improved the overall performance of the system and see if we can improve further.

# 4. Reflection

I learned that an empty queue does not always mean that a program is done working, especially when jobs are being submitted over time.

I also learned that the conditions used to shut down a multithreaded program are important because stopping too early can result in jobs not being completed.


## Cycle 5 - Optimization

# 0. Perplexity

After fixing all the original failed test, there is now great improved performance with the program completing the jobs in around 40 second instead of 201 seconds. However, the comparison test showed that the solution was still performing almost the same as the baseline.

I want to find a way to improve the sheduling algorithm so that the solution could complete the jobs faster.

# 1. Comprehension

I looked at the pop function in solution.rs and noticed that the program uses FIFO scheduling. The function only checks the first job in the queue. If that job does not fit within the available resources, the remaining jobs have to wait.

This can cause available worker slots and budget to go unused, even when other jobs in the queue could be executed.

According to CLIENT.md, the scheduling policy is allowed to return jobs in a different order as long as the resource limits are respected and every job is completed.

# 2. Engagement

--Attempt 1--

I looked through the pop function to understand how the program selects the next job. I noticed that it only checks the first job instead of checking whether any of the other waiting jobs fit.

--Consultation 1--

I consulted ChatGPT about ways to improve the scheduling algorithm. I learned that the issue is known as head-of-line blocking.

One possible solution is to use first-fit scheduling, which searches through the queue and selects the first job that fits within the available resources.

I also learned that this approach could cause jobs with higher costs to wait longer, which is something to consider when evaluating the results.

--Implementation 1--

I added a new test called scheduler_avoids_head_of_line_blocking to test.rs. The test checks whether the scheduler can select a job costing 10 units when the first two jobs cost 35 units and only 30 units of budget are available.

--Attempt 2--

I changed the pop function in solution.rs to use first-fit scheduling instead of FIFO. Rather than only checking the first job, the function now searches through the queue and selects the first job that fits within the available resources.

--Implementation 2--

After making the changes, I ran the new test using:

cargo test scheduler_avoids_head_of_line_blocking -- --nocapture

The test passed, which showed that the scheduler could select a job even when the first job in the queue did not fit.

I then ran all the tests using:

cargo test --all-targets

The results were: 21 passed, 0 failed, 1 ignored

Since all the tests passed, I ran the comparison test to see whether first-fit scheduling improved the overall completion time.

The results were:
Baseline: 41.200 seconds
Solution: 43.299 seconds
Time saved: -5.09%

Although the new scheduling algorithm passed all the tests, it took longer to complete the jobs than the baseline. This was not the result I expected, so I wanted to investigate why the performance decreased.

--Attempt 3--

Since the first comparison showed that first-fit scheduling was slower than the baseline, I decided to run the comparison test two more times to see if the results would be consistent.

The results were:

Run 2:
Baseline: 39.650 seconds
Solution: 39.075 seconds
Time saved: +1.45%

Run 3:
Baseline: 41.374 seconds
Solution: 43.778 seconds
Time saved: -5.81%

--Consultation 2--
I consulted ChatGPT about why first-fit scheduling might be performing worse than FIFO.

One possible reason is that jobs with lower costs can repeatedly move ahead of jobs with higher costs. This could cause more expensive jobs to accumulate toward the end of the workload.

Another possible solution is best-fit scheduling, which prioritizes the job that uses the most available budget without exceeding the resource limits.

--Implementation 3--

I added another test called scheduler_selects_best_fit to tests.rs. This test checks whether the scheduler selects the job with the highest cost that fits within the available budget.

I then modified the pop function in solution.rs to use best-fit scheduling. Instead of selecting the first job that fits, the function searches through the queue and selects the job with the highest cost that fits.

--Attempt 4--

After making the changes, I ran the tests again, and they passed.
I then ran the comparison test to see whether best-fit scheduling improved the completion time.

The results were:
Baseline: 38.608 seconds
Solution: 40.595 seconds
Time saved: -5.15%

Although best-fit scheduling passed the correctness tests, the first comparison showed that it was slower than the baseline. I decided to run additional comparisons before determining whether this scheduling algorithm was worth keeping.

--Implementation 4--

I ran the comparison test two more times to determine whether best-fit scheduling could provide a consistent improvement.
The results were:

Run 2:
Baseline: 39.273 seconds
Solution: 36.899 seconds
Time saved: +6.04%

Run 3:
Baseline: 39.167 seconds
Solution: 36.867 seconds
Time saved: +5.87%

We can see that Best-fit performed better than the baseline in two out of three runs. It also performed better than first-fit scheduling.

--Attempt 5--

Although best-fit scheduling showed an improvement over the baseline, I wanted to see if the completion time could be improved further.

I noticed that both first-fit and best-fit scheduling consider the available resources but do not consider how long each job takes to execute.

--Consultation 3--

I consulted ChatGPT about other scheduling algorithms that could improve the overall completion time.

One possible solution is Longest Job First, which prioritizes the job with the longest execution duration that fits within the available resources.

The idea is to prevent longer jobs from accumulating toward the end of the workload. I decided to test this approach and compare its performance with the previous scheduling algorithms.

--Attempt 6--

After implementing Longest Job First, I ran the new scheduling test and the full test suite. The tests passed, showing that the new scheduling algorithm worked without introducing any new correctness issues.
I then ran the comparison test to determine whether prioritizing longer jobs improved the overall completion time.

The results were:
Baseline: 41.634 seconds
Solution: 45.829 seconds
Time saved: -10.08%

Although the scheduling algorithm worked correctly, the first comparison showed a decrease in performance. I decided to run two additional comparisons to determine whether the results were consistent.

--Implementation 6--

I ran the comparison test two more times to determine whether Longest Job First would provide better results.
The results were:

Run 2:
Baseline: 39.924 seconds
Solution: 43.155 seconds
Time saved: -8.09%

Run 3:
Baseline: 37.587 seconds
Solution: 40.640 seconds
Time saved: -8.12%

Longest Job First performed worse than the baseline in all three comparisons. After reviewing the results from all three scheduling algorithms, I determined that best-fit provided the best overall performance in my experiments.

--Attempt 7--
After reviewing the performance results, I decided to return to best-fit scheduling because it provided the best overall improvement.
I restored the previous best-fit implementation in solution.rs and replaced the Longest Job First test with the previous best-fit test in tests.rs.

--Implementation 7--

After restoring best-fit scheduling, I ran the tests again to make sure the program still worked correctly and that none of the previous fixes were affected.
All the tests passed, confirming that restoring best-fit did not affect any of the previous fixes. I decided to keep best-fit as the final scheduling algorithm.

# 3. Discourse

During this cycle, I experimented with three different scheduling algorithms to improve the overall completion time.

These are the average performance results:

Scheduling Algorithm        Performance
------------------------------------------------
First-fit                   -3.21%
Best-fit                    +2.30%
Longest Job First           -8.80%

First-fit allowed jobs to move ahead when the first job in the queue did not fit, but it did not improve the overall completion time on average.

Longest Job First prioritized jobs based on their execution duration, but it performed worse than the baseline in all three comparisons.

Best-fit provided the best average results by prioritizing jobs with the highest resource cost that fit within the available budget. Based on these results, I decided to use best-fit as my final scheduling algorithm.

# 4. Reflection

I learned that changing a scheduling algorithm does not always result in better performance, even when the algorithm seems like a good solution.

I also learned the importance of running performance tests multiple times instead of relying on a single result. Best-fit performed worse in its first comparison but performed better in the next two.
Testing different approaches helped me understand the advantages and disadvantages of each scheduling algorithm. It also helped me make a decision based on actual results rather than assumptions.

Although best-fit only provided a small improvement over the corrected baseline, the combination of the previous concurrency fixes and scheduling changes significantly improved the program compared to its original implementation.

## Cycle 6 - Validation

# 0. Perplexity

After fixing the original issues and experimenting with different scheduling algorithms, I wanted to make sure that the final implementation met all the client's requirements.

# 1. Comprehension

I reviewed the changes made throughout the previous cycles and identified the main improvements:

Fixed the worker concurrency issue.
Fixed the budget reservation issue.
Fixed the premature termination issue.
Improved the scheduling algorithm using best-fit.
Added tests to verify the changes.

The final program should complete all 1000 jobs, respect the worker and budget limits, release all reserved resources, and improve the overall completion time compared to the original implementation.

# 2. Engagement

--Attempt 1--

I reviewed CLIENT.md and the changes made to solution.rs and tests.rs to make sure the final implementation followed the client's requirements.

--Consultation 1--

I consulted ChatGPT about how to perform the final validation of the program.

I decided to run the full test suite, execute the complete workload, compare the final implementation against the baseline, and verify that only the permitted files were modified.

--Implementation 1--

I ran the full test suite in both debug and release mode to verify that the final implementation worked correctly.
All 22 regular tests passed with no failures. The comparison test was ignored by default and was executed separately.
These results confirmed that the original failing tests had been resolved and that the tests I added throughout the project also passed.

--Attempt 2--

I ran the complete workload using cargo run --release to determine how much the program had improved.

--Implementation 2--

The final workload produced the following results:

Completed jobs: 1000
Completion time: 38.67 seconds
Average wait: 9361.42 ms
Average turnaround: 9570.29 ms
Peak reserved slots: 8/8
Peak budget: 100/100
Final reserved slots: 0
Final budget: 0

All 1000 jobs were completed successfully without exceeding the available resource budget.

Compared to the original completion time of 201.01 seconds, the final implementation showed a reduction of approximately 80.76%. The average waiting time and turnaround time were also significantly reduced.

Although the original and final runs used separately generated workloads, the results show a significant improvement in the overall performance.

--Attempt 3--

I ran one final comparison between the baseline and the solution to verify the performance of the best-fit scheduling algorithm.

--Implementation 3--

The final comparison produced the following results:

Baseline: 39.640 seconds
Solution: 36.759 seconds
Time saved: 7.27%

I combined these results with the previous three best-fit comparisons.

The average baseline completion time was 39.172 seconds, while the average solution completion time was 37.780 seconds. This resulted in an average performance improvement of approximately 3.55%.

Best-fit performed better than the baseline in three out of four comparisons.

# 3. Discourse

Throughout this project, I identified and resolved several issues that affected both the correctness and performance of the program.

The first major issue was that the workers were holding the receiver lock while executing jobs, which prevented them from working concurrently. Fixing this issue allowed multiple workers to execute jobs at the same time.

The second issue involved resource reservation. By reserving the budget when jobs were dispatched, the program was able to prevent jobs from exceeding the available resources.

The third issue caused the manager to terminate before all jobs had arrived. Changing the termination condition allowed the program to continue accepting jobs until the producer was finished.

Finally, I experimented with first-fit, best-fit, and Longest Job First scheduling. Based on the comparison results, I selected best-fit as the final scheduling algorithm.

The final implementation completed all 1000 jobs, respected the resource limits, and passed all the tests.

--Peer Comparison--

After reviewing the solutions of two of my classmates, I noticed that we identified similar problems with worker locking, budget reservation, and premature termination. However, we took different approaches to improving the scheduling performance.

Tommy's solution prioritized longer CPU jobs while reserving budget space for expensive jobs. This approach helped prevent smaller jobs from continuously using the available budget and delaying larger jobs. The final benchmark showed a 5.65% improvement over the baseline.

Bruno's solution combined longest-first, FIFO, and cheapest-first scheduling. Instead of relying on a single scheduling algorithm, the solution used FIFO as a fallback and selected cheaper jobs under certain conditions. This approach showed an average improvement of 3.13% across four benchmark runs.

My solution used best-fit scheduling, which prioritizes the job with the highest resource cost that fits within the available resources. My final comparison showed a 7.27% improvement, with an average improvement of 3.55% across four benchmark runs.

| Solution    | Scheduling Method | Performance Improvement |
----------------------------------------------------------
| My solution | Best-fit          | 3.55% average |
| Tommy       | Reserved CPU capacity | 5.65% |
| Bruno       | Longest-first, FIFO, and cheapest-first | 3.13% average |

Comparing these solutions helped me understand that there are multiple ways to improve scheduling performance. I found it interesting that both classmates experimented with more complex scheduling methods, while my final solution relied on a single scheduling approach.

Since we used separately generated workloads, the results cannot be directly compared to determine which solution is better. However, all three approaches demonstrated improvements over their respective baselines.

# 4. Reflection

This project helped me gain a better understanding of concurrency, synchronization, resource management, and scheduling.

One of the most important things I learned was how a small mistake, such as holding a lock longer than necessary, could have a major impact on the performance of a program.

I also learned that a program can appear to work correctly while still having problems that only become noticeable under certain conditions. Adding tests helped me identify these problems and verify that my changes resolved them.

Experimenting with different scheduling algorithms showed me that an approach that seems better in theory does not always produce better results. Running multiple comparisons helped me make a decision based on actual performance rather than assumptions.

Using the cycle process allowed me to break the project into smaller problems instead of trying to fix everything at once. Consulting ChatGPT also helped me understand the issues, explore possible solutions, and develop tests to verify the changes.

Overall, I was able to resolve the original issues and significantly improve the performance of the program while meeting the client's requirements.

Reviewing my classmates' solutions also helped me understand that there is not always one correct approach to improving performance. Although we fixed similar problems, we experimented with different scheduling methods. If I were to continue working on this project, I would explore combining scheduling algorithms or reserving budget space for larger jobs to see if either approach could improve my solution further.