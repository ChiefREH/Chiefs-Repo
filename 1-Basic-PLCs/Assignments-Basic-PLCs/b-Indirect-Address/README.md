# INDIRECT ADDRESSING

- Substitute a hard-coded Array element (value) with a **CTU.ACC**
- Hard-coded:
    - My_Storage[3]
- Soft-coded:
    - Dim 1 Array: My_Storage[Index_1.ACC]
    - Dim 2 Array: My_Storage[Index_1.ACC,Index_2.ACC]
    - Dim 3 Array: My_Storage[Index_1.ACC,Index_2.ACC,Index_3.ACC]


>Similar to using Registers **R[ ]** in Robotics

- There are dangers when writing to arrays that don't exist
- **Major Faults** will arise if you try to move data to an **Array that does not exist!**


## DEMO: MANUAL PUSH

- Create a DINT[3]
- Using INDIRECT ADDRESSING, manually "push" these numbers to the Array:
    - DINT[0]: 123
    - DINT[1]: 456
    - DINT[2]: 789



## DEMO: MANUAL PULL

- Create a DINT[3]
- Store these numbers in the Array:
    - DINT[0]: 123
    - DINT[1]: 456
    - DINT[2]: 789


Using INDIRECT ADDRESSING, manually "pull" one value at a time and move it to the output module.
