# Welcome to the API-Project wiki!

backend/routes/api/spots.js 

***
router.get('/', async (req, res) => {
    const errors = {};
    let { page, size, maxLat, minLat, minLng, maxLng, minPrice, maxPrice } = req.query;
  
    page = page ? parseInt(page) : 1;
    size = size ? parseInt(size) : 20;
  
    if (isNaN(page) || page < 1 || page > 10) {
      errors.page = 'Page must be between 1 and 10';
    }
  
    if (isNaN(size) || size < 1 || size > 20) {
      errors.size = 'Size must be between 1 and 20';
    }
  
    if (maxLat !== undefined && isNaN(maxLat)) {
      errors.maxLat = 'Maximum latitude is invalid';
    }
  
    if (minLat !== undefined && isNaN(minLat)) {
      errors.minLat = 'Minimum latitude is invalid';
    }
  
    if (minLng !== undefined && isNaN(minLng)) {
      errors.minLng = 'Minimum longitude is invalid';
    }
  
    if (maxLng !== undefined && isNaN(maxLng)) {
      errors.maxLng = 'Maximum longitude is invalid';
    }
  
    if (minPrice !== undefined && (isNaN(minPrice) || minPrice < 0)) {
      errors.minPrice = 'Minimum price must be greater than or equal to 0';
    }
  
    if (maxPrice !== undefined && (isNaN(maxPrice) || maxPrice < 0)) {
      errors.maxPrice = 'Maximum price must be greater than or equal to 0';
    }
  
    if (Object.keys(errors).length > 0) {
      return res.status(400).json({
        message: 'Bad Request',
        errors: errors
      });
    }
  
    const where = {};
    if (maxLat !== undefined) {
      where.lat = {
        [Op.lte]: parseFloat(maxLat)
      };
    }
  
    if (minLat !== undefined) {
      where.lat = {
        [Op.gte]: parseFloat(minLat)
      };
    }
  
    if (minLng !== undefined) {
      where.lng = {
        [Op.gte]: parseFloat(minLng)
      };
    }
  
    if (maxLng !== undefined) {
      where.lng = {
        [Op.lte]: parseFloat(maxLng)
      };
    }
  
    if (minPrice !== undefined) {
      where.price = {
        [Op.gte]: parseFloat(minPrice)
      };
    }
  
    if (maxPrice !== undefined) {
      where.price = {
        [Op.lte]: parseFloat(maxPrice)
      };
    }
  
    const pagination = {
      limit: size,
      offset: size * (page - 1)
    };
  
      const allSpots = await Spot.findAll({
        include: [
          { model: Review },
          { model: SpotImage }
        ],
        where: where,
        ...pagination
      });
  
      const spots = allSpots.map(spot => {
        const avgRating = spot.Reviews.reduce((sum, review) => sum + review.stars, 0) / spot.Reviews.length;
        const previewImage = spot.SpotImages.find(image => image.preview === true);
  
        return {
          id: spot.id,
          ownerId: spot.ownerId,
          address: spot.address,
          city: spot.city,
          state: spot.state,
          country: spot.country,
          lat: parseFloat(spot.lat),
          lng: parseFloat(spot.lng),
          name: spot.name,
          description: spot.description,
          price: parseFloat(spot.price),
          createdAt: spot.createdAt,
          updatedAt: spot.updatedAt,
          avgRating: isNaN(avgRating) ? 0 : avgRating,
          previewImage: previewImage ? previewImage.url : 'No preview image found'
        };
      });
  
      return res.status(200).json({
        Spots: spots,
        page: page,
        size: size
      });
  });
***

  
## 1. Was there something that you really struggled with and had to come up with a creative solution for?
In this code snippet, one aspect that was a creative solution is the error handling for validating the query parameters. Instead of using multiple if-else statements for each validation check, an object called errors is used to store the error messages. The code iterates through the query parameters and checks for various conditions, such as checking if the page is within a valid range or if the size is between 1 and 20. Any errors encountered are added to the errors object. This approach allows for a more concise and maintainable way of handling validation errors.

## 2. What did you struggle with most during the project (time management, querying, etc.)? What lessons will you carry with you to your next project to reduce that struggle?
One challenge in backend development I face is efficient querying and data retrieval. When working with databases, it can be challenging to optimize queries and ensure that the application performs well, especially when dealing with large datasets. To improve time management and query optimization in future projects, here are some key lessons that help. Plan and design the database schema carefully to ensure it aligns with the application's requirements and avoids unnecessary complications.

## 3. Is there any advice you could give to another developer looking to do the same thing as you?
Plan and understand the requirements. Spend time analyzing the project requirements and understanding the desired functionality. Clarify any uncertainties before starting the process. "Trust the process" - Oscar 