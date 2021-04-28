**fersoft@DESKTOP-9C6VMVN:~/ieat$ rspec spec/models/restaurant_spec.rb**<br>
.<br>

Finished in 0.06415 seconds (files took 1.24 seconds to load)<br>
1 example, 0 failures<br>

example:

``` require 'rails_helper'

RSpec.describe Restaurant do
  context 'testing total of products' do
    it 'return total of products for a specific restaurant' do
      restaurant = Restaurant.create(name: 'restaurante 1', address: 'end 1')

      product1 = Product.create(restaurant: restaurant, name: 'p1', value: 10)
      product2 = Product.create(restaurant: restaurant, name: 'p2', value: 20)

      expect(restaurant.total_of_products).to eq 2
    end
  end
end
```
