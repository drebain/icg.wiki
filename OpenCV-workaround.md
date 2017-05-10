```cpp
    void show(){
        /// Display the image
        //cv::imshow("image", image);
        //cv::waitKey(0);
        for (int i = 0;i < cols;i++) {
            for (int j = 0;j < rows;j++) {
                std::cout << (*this)(i,j) << " ";
            }
            std::cout << std::endl;
        }
        std::cout << image << std::endl;
    }

    /// Use files with "*.png" extension
    void save(const std::string& filename){
        //cv::imwrite(filename, image);
    }
```