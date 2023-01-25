**BatchedJobScheduler**   
Create a scheduler capable of executing maximum `batchSize` amount of jobs each `YieldInstruction`. Useful for splitting heavy jobs in multiple subroutines.

**UpdateJob**   
Create a job that runs every defined `updateTime`. For performance purposes the job does not automatically execute, instead its internal state must be upated by calling `Step(float deltaTime)`.