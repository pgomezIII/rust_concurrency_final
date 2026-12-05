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


## Cycle 2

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

# 3. Discourse

The issue was that the mutex was being held for longer than necessary. Since the mutex was basically locked during job execution the other workers could not receive their own jobs.

By receiving the job separately, the mutex releases before the worker starts a job, which allows other workers to start their own.

The new test confirms the issue as well as the fix and improved completion time.

# 4. Reflection

I learned that just because multiple threads are created does not mean they will execute concurrently. The way mutexes are used can affect how much work the threads are able to do at the same time. Limiting how long the mutex is locked is also important as for this system, we need them to only receive a job, not the full execution of it. Also adding a test before making changes to the code is useful by helping confirm the problem as well as seeing the fix and changes after resolving the problem.
