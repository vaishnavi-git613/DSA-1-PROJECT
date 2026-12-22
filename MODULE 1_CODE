
import java.util.*;

public class Module1 {

    public static void main(String[] args) {

        String[] bloodGroups = {
            "A+", "O+", "A+", "B+", "O+", "AB+", "A+"
        };

        // HashMap to count blood units
        HashMap<String, Integer> inventory =
            new HashMap<>();

        for (String group : bloodGroups) {

            inventory.put(
                group,
                inventory.getOrDefault(group, 0) + 1
            );
        }

        System.out.println("Blood Bank Inventory:");

        for (String group : inventory.keySet()) {
            System.out.println(
                group + " = " + inventory.get(group)
            );
        }

        // HashSet to identify duplicate blood groups
        HashSet<String> seen = new HashSet<>();

        System.out.println("\nDuplicate Blood Groups:");

        for (String group : bloodGroups) {

            if (!seen.add(group)) {
                System.out.println(group);
            }
        }

        // Check availability
        String requiredGroup = "A+";

        if (inventory.containsKey(requiredGroup)) {
            System.out.println(
                "\n" + requiredGroup +
                " units available: " +
                inventory.get(requiredGroup)
            );
        } else {
            System.out.println("Blood group unavailable");
        }
    }
}
