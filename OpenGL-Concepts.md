All of the concepts under this page refers to this page: [Learn OpenGL](https://learnopengl.com/)

# Hello Triangle
VAO - Represents how the array of VBO should be rendered
VBO - Represents the buffer data on GPU that will be rendered

Step by step
1. Create vertex shader → defines vertex transformation
2. Create fragment shader → defines pixel color
3. Link shaders into a program
4. Generate VAO → stores vertex attribute configuration
5. Bind VAO
6. Generate VBO → allocate GPU memory
7. Bind VBO
8. Upload vertex data into VBO
9. Call glVertexAttribPointer → describe vertex layout
10. Enable vertex attribute
11. In render loop:
   * Use shader program
   * Bind VAO
   * Draw
