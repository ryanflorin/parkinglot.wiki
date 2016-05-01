This page is a quick refresher on pointers


The following page is written in the context of a job.


A new instance of a pointer much be created as so: 
  Job* job = new Job();

job is now a pointer to a "new job" that has been created.  job is really just a memory address that is the location of the job.  If I want to actually access the Job object, I need to use the proper syntax:
std::cout << job << std::endl;    // This will print the address of the job, since job is just a pointer
std::cout << *job << std::endl;    // This will print the job (assuming the << has been overridden)
std::cout << &job << std::endl;    // This will print the address of the job pointer.

Each of the above reference and dereference operators are important in different circumstances.

Suppose we create a Job.
  Job job;

To get a pointer to this job, we need to dereference job.
  Job* jobpointer = &job;   // This sets jobpointer to the address of the job.

Of course, in the above example, the job would be good only in the context.
Suppose the following:

Job* GetJobPointer()
{
  Job job;
  return &job;
}

Once the function is complete, the job is lost, but notice the return value is a Job*.  What will this actually point to?   Nothing at all!  In this case we should really do the following:

Job* GetJobPointer()
{
  Job* job = new Job();
  return job;
}

