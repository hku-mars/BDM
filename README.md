<div align="center">
    <h2>Memory-Efficient Boundary Map for Large-Scale Occupancy Grid Mapping</h2>
    <h3>The International Journal of Robotics Research (IJRR)' 26</h3>
    <br>
        Benxu Tang, 
        Yunfan Ren, 
        Yixi Cai, 
        Fanze Kong, 
        Wenyi Liu, 
        Fangcheng Zhu, 
        Longji Yin, 
        Liuyu Shi <br>and Fu Zhang
    <p>
        <h45>
            <br>
           <img src='./assets/MARS_logo.svg' alt='HKU MaRS Lab' width="200">
            <br>
        </h5>
    </p>
    <a href="https://www.bilibili.com/video/BV1sQPkzpEGk"><img alt="Bilibili" src="./assets/Video-Bilibili-blue.svg"/></a>
    <a href="https://www.youtube.com/watch?v=GzunpivVaag"><img alt="Youtube" src="./assets/Video-Youtube-red.svg"/></a>
</div>

# Updates
* The code is available upon request at this stage
* **May 17, 2026** - 🎉 Our paper has been awarded as **IJRR Paper of the Season (Q3 2026) – Honorable Mention**!
* **March 2, 2026** - The final paper is now featured on [*Sage Journals*](https://journals.sagepub.com/doi/10.1177/02783649261425266).
* **Jan. 27, 2026** - 🎉 Our paper has been accepted by *IJRR*! 

The accepted manuscript is also aviliable at [here](./paper/IJRR_Tang.pdf). 
The final version is available at [Sage Journals](https://journals.sagepub.com/doi/10.1177/02783649261425266)

# Source Code
Unfortunately, at this stage, the code is limited to academic use only. We are required to share the code upon request at this stage. Please allow 24 hours for us to process your request. If you do not receive access after 24 hours, please feel free to contact tangbenx@connect.hku.hk.

Please fill out this [Google Form](https://forms.gle/dqnk824Mb9oukVGL8) to request code access.

Thank you very much for your interest in our work. Please feel free to open an issue or contact tangbenx@connect.hku.hk should you have any questions.

If you find it useful, please consider starring the repo!🌟

## Usage
Currently, we provide two example rosbags (`hku.bag` and `kitti_00.bag`) so you can quickly test the code with a single command.
### How to launch
Test the `hku` sequence
```
roslaunch bdm process_bag_hku.launch bag_file:=/PATH/TO/YOUR/BAG/hku.bag
```

Test the `kitti_00` sequence
```
roslaunch bdm process_bag_kitti_00.launch bag_file:=/PATH/TO/YOUR/BAG/kitti_00.bag
```

### Params
In launch file:

- `resolution`: Change the mapping resolution
- `debug_en`: Set to `false` to test the complete sequence


# Highlight
Here is a visualization of the boundary map after the real-world navigation task.
(Click to view the full navigation demo video)
[![Video Demo](./assets/final_map.gif)](https://www.youtube.com/watch?v=GzunpivVaag)


# Citation
If you want to use BDM in your research or project, please cite:
```
@article{tang2026memory,
  title={Memory-efficient boundary map for large-scale occupancy grid mapping},
  author={Tang, Benxu and Ren, Yunfan and Cai, Yixi and Kong, Fanze and Liu, Wenyi and Zhu, Fangcheng and Yin, Longji and Shi, Liuyu and Zhang, Fu},
  journal={The International Journal of Robotics Research},
  pages={02783649261425266},
  year={2026},
  publisher={SAGE Publications, Sage UK: London, England}
}
```
